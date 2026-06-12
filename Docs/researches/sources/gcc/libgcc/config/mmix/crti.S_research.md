# Research: sources/gcc/libgcc/config/mmix/crti.S

## Purpose
This is the MMIX crt entry-side runtime fragment. It acts as the practical crt0-equivalent for MMIX simulator environments, sets up execution and data validation, initializes the stack, enters `_init`, and then transfers control to `main`.

## Important APIs/Data Structures
Key symbols include _init, _fini and sections .init, .fini. The file defines sentinel data such as `dstart`, tables describing text and data spans, and the simulator entry symbol `Main`.

## Control Flow
`Main` initializes the global register count, validates mapped `.text` and `.data` address ranges with `PRELD`, sets the stack pointer, runs `_init`, adapts arguments for the chosen ABI, calls `main`, and jumps to `exit`. The file also opens the `.init` and `.fini` fragments, including registration of `_fini` with `atexit`.

## Dependencies
It depends on the MMIX simulator conventions, linker-provided symbols such as `__Stack_start`, `_init`, `__etext`, `_end`, and the external `exit` and `atexit` routines.

## Integration Points
This file is the first code entered by the simulator for MMIX targets, so it integrates startup policy, ABI adaptation, and constructor/finalizer sequencing in one place.

## Risks
The startup logic assumes simulator-specific memory validation behavior and exact linker-script symbol placement. If either side changes, failures can happen before `main`, making them difficult to diagnose.

## Test/Build Signals
These files mostly validate through successful link composition of the MMIX runtime image. A simple execution path from simulator entry through `_init`, `main`, and termination is the key runtime signal.
