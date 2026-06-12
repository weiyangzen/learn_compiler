# Research: sources/gcc/libgcc/config/aarch64/crti.S

## Purpose
This file provides the opening half of the AArch64 `.init` and `.fini` startup routines by establishing a stack frame and saving call-preserved registers.

## Important APIs/Data Structures
It defines the `_init` and `_fini` symbols and the local `FUNC_START` macro, which pushes `x29`, `x30`, and the other callee-saved register pairs.

## Control Flow
There is no branchy logic: the file emits section prologues for `.init` and `.fini`, aligns them, declares the global symbols, and executes the save sequence. It relies on `crtn.S` to supply the matching epilogue and `ret`.

## Dependencies
It depends on `aarch64-asm.h` for symbol typing and on `Makefile.in` rules that compile `config/$(cpu_type)/crti.S` through the C preprocessor.

## Integration Points
The startup objects generated from this file are linked into executables and DSOs as the front half of initialization/finalization sections.

## Risks
This file and `crtn.S` must remain perfectly matched; the comments explicitly call out that changing one requires changing the other. Any register-save mismatch would corrupt startup/teardown.

## Test/Build Signals
Build signals are the `crti$(objext)` rule in `libgcc/Makefile.in` and successful assembly preprocessing. Runtime signals are correct execution of `.init`/`.fini` wrappers without clobbering preserved registers.
