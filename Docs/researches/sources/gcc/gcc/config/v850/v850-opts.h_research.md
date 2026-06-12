# Research: sources/gcc/gcc/config/v850/v850-opts.h

## Purpose
This header defines the V850 small-memory classification enum used to describe which specialized base-register data area an object should use.

## Important APIs/Data Structures
- `enum small_memory_type` is the entire payload:
  - `SMALL_MEMORY_TDA` for the tiny data area using `EP`
  - `SMALL_MEMORY_SDA` for the small data area using `dp`
  - `SMALL_MEMORY_ZDA` for the zero data area using `r0`
  - `SMALL_MEMORY_max` as a bounds/sentinel value

## Control Flow
There is no executable logic. This file provides symbolic constants that other V850 code can store, compare, or switch on when deciding how to classify or place data.

## Dependencies
- Protected by `#ifndef V850_OPTS_H`.
- Depends only on the consumers that interpret these enum values; the comments indicate the register conventions associated with each data area.

## Integration Points
- Likely used by option handling and by data-placement logic elsewhere in the V850 backend.
- The enum complements the pragma-driven data-area selection in `v850-c.cc`, which manipulates related tiny/small/zero data concepts.

## Risks
- Even though the file is small, the numeric stability of enum values may matter if stored in tables or compared across compilation units.
- The comments are part of the contract; changing the associated base-register meaning would be an ABI change for the backend.

## Test/Build Signals
- Build-time compilation of V850 consumers is the main signal.
- End-to-end tests that verify tiny/small/zero data placement are the practical validation that these symbolic categories remain correctly interpreted.
