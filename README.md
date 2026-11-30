<div align="center">

# Deques & Guitar Hero

Two generic double-ended queues, and a Karplus-Strong guitar synthesizer built on top of them

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![JUnit](https://img.shields.io/badge/tests-JUnit%204-25A162)
![Course](https://img.shields.io/badge/UC%20Berkeley-CS%2061B-003262)

<img src="docs/images/guitar-string-waveform.png" alt="Waveform produced by GuitarString" width="760">

</div>

## Overview

Project 1 for UC Berkeley's CS 61B (Data Structures). The project has two parts:

1. **[`deque`](#part-1-deque--linkedlistdeque-and-arraydeque)**: two implementations of a
   generic `Deque<T>` interface, one backed by a circular doubly linked list and one by a
   resizing circular array.
2. **[`gh2`](#part-2-gh2--guitar-hero-synthesizer)**: a plucked-string sound synthesizer
   (`GuitarString`) that uses a deque as its ring buffer, plus small clients that play it
   from the keyboard or from a MIDI file.

## Part 1: `deque` — LinkedListDeque and ArrayDeque

Both classes implement the `Deque<T>` interface (`addFirst`, `addLast`, `removeFirst`,
`removeLast`, `get`, `size`, `isEmpty`, `printDeque`, `equals`).

| | `LinkedListDeque<T>` | `ArrayDeque<T>` |
|---|---|---|
| Backing store | circular doubly linked list with a single sentinel node | circular array with `nextFirst` / `nextLast` pointers |
| Add / remove at either end | constant time | constant time (amortized over resizes) |
| `get(i)` | walks the list (plus a `getRecursive` variant) | constant time, `arr[(nextFirst + 1 + i) % length]` |
| Memory | one node per item | starts at 8 slots, doubles when full, halves when less than half full (never below 8) |

Highlights:

- Wrap-around indexing uses `Math.floorMod` so indices stay valid when the front pointer
  moves past index 0.
- `resize` copies items in logical order into a new array, so the deque is "unrolled"
  starting at index 0 after each resize.
- `equals` compares contents in order against **any** `Deque`, so an `ArrayDeque` and a
  `LinkedListDeque` holding the same items are equal.

Example (real output):

```java
Deque<Integer> d = new ArrayDeque<>();
for (int i = 1; i <= 3; i++) d.addLast(i);
d.addFirst(0);
d.printDeque();                    // 0 1 2 3
d.removeFirst(); d.removeLast();   // returns 0, then 3
d.get(0);                          // 1
Deque<Integer> l = new LinkedListDeque<>();
l.addLast(1); l.addLast(2);
l.equals(d);                       // true
```

Tests: `tests/deque/ArrayDequeTest.java` and `tests/deque/LinkedListDequeTest.java`
(16 JUnit tests, including mixed add/remove/get sequences and resizing). All pass.

## Part 2: `gh2` — Guitar Hero synthesizer

`GuitarString` simulates a vibrating string with the **Karplus-Strong** algorithm:

1. **Buffer**: a `Deque<Double>` of length `round(44100 / frequency)`, filled with zeros.
2. **`pluck()`**: replaces every value with white noise in `[-0.5, 0.5)`.
3. **`tic()`**: removes the front sample and appends `0.996 * (front + next) / 2`.
   Averaging acts as a low-pass filter and the 0.996 factor makes the note decay.
4. **`sample()`**: returns the front of the buffer, which is sent to the speaker.

The figure at the top was produced by plucking a real `GuitarString(440.0)` and recording
`sample()` / `tic()` for 1.5 seconds: the note starts as noise, settles into a periodic
waveform at 440 Hz, and fades out.

Clients:

| Class | What it does |
|---|---|
| `GuitarHeroLite` | Opens a StdDraw window; press `a` or `c` to pluck concert A (440 Hz) or concert C. |
| `GuitarPlayer` | Plays a MIDI file with one `GuitarString` per MIDI note (128 strings). |
| `TTFAF` | Plays a song embedded in the source (Base64 + gzip MIDI) through `GuitarPlayer`. |

`GuitarPlayer`, `TTFAF` and `TestGuitarString` were provided by course staff.

## Project Structure

```
.
├── src/
│   ├── deque/
│   │   ├── Deque.java             # Deque<T> interface
│   │   ├── LinkedListDeque.java   # circular sentinel doubly linked list
│   │   └── ArrayDeque.java        # resizing circular array
│   └── gh2/
│       ├── GuitarString.java      # Karplus-Strong string backed by a Deque
│       ├── GuitarHeroLite.java    # 2-key keyboard instrument
│       ├── GuitarPlayer.java      # MIDI player (course-provided)
│       └── TTFAF.java             # embedded-song demo (course-provided)
├── tests/
│   ├── deque/                     # ArrayDequeTest, LinkedListDequeTest
│   └── gh2/                       # TestGuitarString (plays audio)
├── docs/images/                   # README images
└── archive/                       # original IDE config and build output
```

## Getting Started

Prerequisites: JDK 17+, [`algs4.jar`](https://algs4.cs.princeton.edu/code/) (for
`StdAudio` / `StdDraw`), and JUnit 4 (`junit-4.13.2.jar`, `hamcrest-core-1.3.jar`).

```bash
mkdir -p out
javac -cp algs4.jar:junit-4.13.2.jar -d out src/deque/*.java src/gh2/*.java tests/deque/*.java tests/gh2/*.java

# Run the deque tests
java -cp out:algs4.jar:junit-4.13.2.jar:hamcrest-core-1.3.jar org.junit.runner.JUnitCore \
  deque.ArrayDequeTest deque.LinkedListDequeTest

# Play the synthesizer (sound on)
java -cp out:algs4.jar gh2.GuitarHeroLite   # press a / c in the window
java -cp out:algs4.jar gh2.TTFAF            # plays the embedded song
```

## Tech Stack

Java 17, JUnit 4, Princeton `algs4` (`StdAudio`, `StdDraw`), `javax.sound.midi`.

## Acknowledgments

Built for UC Berkeley CS 61B (Data Structures). The `Deque` interface skeleton, test
skeletons, `GuitarPlayer`, `TTFAF` and `TestGuitarString` were provided by course staff
(Josh Hug, Eli Lipsitz and others). I implemented `LinkedListDeque`, `ArrayDeque`,
`GuitarString`, and the deque tests.
