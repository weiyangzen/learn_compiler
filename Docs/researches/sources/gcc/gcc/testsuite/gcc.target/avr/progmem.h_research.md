# Research: sources/gcc/gcc/testsuite/gcc.target/avr/progmem.h

## Purpose
This file is a shared helper/header test fixture under GCC's AVR target testsuite. Its main surface is macro-based, especially PROGMEM, PSTR, pgm_read_char, pgm_read_char. The filename indicates it preserves behavior for the regression tracked by `progmem.h`.

## Important APIs/Data Structures
Macros of note: `PROGMEM`, `PSTR`, `pgm_read_char`, `pgm_read_char`, `pgm_read_char`.

## Control Flow
Control flow is indirect: consuming test files include this header, then execute the macros/declarations it provides.
The file is declarative, so the interesting control flow is in the compiler pipeline rather than in source-level branching.
Inline assembly participates directly in the flow, so correctness depends on GCC preserving side effects, clobbers, and calling/ISR conventions.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
The test depends on AVR inline assembly syntax and register naming staying compatible with the target backend.

## Integration Points
The main integration point is the generic AVR GCC testsuite harness that compiles or runs this translation unit under target-specific settings.

## Risks
Primary risks: inline assembly can hide undefined assumptions about clobbers, flags, or fixed registers.

## Test/Build Signals
No explicit `dg-*` metadata appears in the file; the signal is the source body itself and whatever harness context includes it.
