# Research: sources/gcc/gcc/config/i386/amxtransposeintrin.h

## Purpose
This file is a deliberate tombstone for removed AMX-TRANSPOSE support. Instead of defining intrinsics, it produces a preprocessing error stating that AMX-TRANSPOSE support was removed starting with GCC 16.

## Important APIs/data structures
There are no APIs or data structures here. The entire file is a single `#error` directive.

## Control flow
Control flow is immediate and compile-time only: any attempted inclusion halts preprocessing with the removal message.

## Dependencies
The file has no code dependencies beyond the preprocessor itself. Its semantic dependency is historical: it preserves a clear failure mode for codebases that still try to include the retired header.

## Integration points
Its integration point is negative rather than functional. It prevents stale code from silently compiling against a removed ISA surface and forces migration or deletion at include time.

## Risks
The main risk is downstream breakage for projects that still expect this header to exist as a functional interface. That breakage is intentional, but it means compatibility fixes must happen outside this file.

## Test/build signals
The expected signal is failure, not success: builds that include this header should stop with the documented diagnostic. A regression would be accidental restoration or suppression of the `#error`.
