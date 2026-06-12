# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/dwarf2-3.h

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses struct definitions and references to keep the stimulus small while forcing the compiler to exercise the `dwarf2-3.h` scenario.

## Important APIs/Data Structures
- Named types: struct point

## Control Flow
This header is declaration-only. It contributes type shape and declaration ordering to includers rather than defining executable control flow.

## Dependencies
- No explicit include dependencies are present; the file is intentionally self-contained apart from the GCC testsuite harness.

## Integration Points
- Other listed files consume this header/source as support input: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/dwarf2-3.c

## Risks
- The reduced cross-file setup means subtle include-order or forward-declaration changes can invalidate the intended scenario quickly.

## Test/Build Signals
- This header has no standalone `dg-*` contract; its build signal is that includers in the same subset compile and then scan debug output successfully.
