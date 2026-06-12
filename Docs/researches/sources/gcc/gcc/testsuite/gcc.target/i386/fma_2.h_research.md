# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma_2.h

## Purpose
This header is shared test infrastructure for the i386 testsuite. It centralizes helper functions, macros, or entry-point scaffolding so multiple companion test files can exercise the same target feature without duplicating logic.

## Important APIs/Data Structures
- Functions defined: `__attribute__`
- Relevant attributes: `sseregparm`
- Preprocessor surface: `fma_2`

## Control Flow
The file centers on a single function body, `__attribute__`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Key macros/config: `fma_2`

## Integration Points
- This file integrates indirectly: companion source files include it, and their DejaGnu directives determine when its contents are compiled or executed.

## Risks
- Because this is a shared header, small macro, type, or data-layout changes can fan out into multiple companion tests at once.

## Test/Build Signals
- Harness mode: no standalone `dg-do`; this file is intended to be included by companion tests.
