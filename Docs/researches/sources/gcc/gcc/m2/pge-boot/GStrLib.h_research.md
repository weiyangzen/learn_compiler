# Research: sources/gcc/gcc/m2/pge-boot/GStrLib.h

## Purpose
This header publishes the fixed-buffer string helper API for gm2 bootstrap code. It acts as the common low-level string toolkit for modules that avoid dynamic strings.

## Important APIs/Data Structures
The surface includes concatenation, comparison, equality, length, copy, substring detection, and leading-whitespace removal. No structs or opaque handles are exported.

## Control Flow
The contract expects callers to provide explicit source and destination bounds for every string parameter. Output-producing calls operate by filling caller-owned buffers rather than allocating memory.

## Dependencies
The header depends only on `stdbool.h` and the generated `EXTERN` conventions. It is safe to include broadly without dragging in other gm2 libraries.

## Integration Points
`GStrCase.cc` explicitly uses `StrLib_StrLen`, and the rest of the bootstrap text stack is written in the same buffer-oriented style. This header therefore defines a foundational ABI for multiple utility modules.

## Risks
The API leaves all capacity management to callers, so truncation is an expected part of normal operation. Semantics such as what counts as whitespace or whether equal strings count as substrings are not obvious from the declarations alone.

## Test/Build Signals
Header-level stability is important because many generated modules likely include it. Runtime tests should focus on boundary conditions around destination sizes and NUL-termination.
