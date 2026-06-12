# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/generate-random_r.c

## Purpose
Implements the reentrant stateful random number generator used by compatibility tests, including state initialization, state switching, seeding, and number production.

## Important APIs/Data Structures
Locally defined aggregate types include `random_poly_info`. Key macros include `TYPE_0`, `BREAK_0`, `DEG_0`, `SEP_0`, `TYPE_1`, `BREAK_1`, `DEG_1`, `SEP_1`, `TYPE_2`, `BREAK_2`. Direct function bodies in this file include `generate_srandom_r`, `generate_initstate_r`, `generate_setstate_r`, `generate_random_r`. The central data structure is `struct generate_random_data`, which carries front/rear pointers, generator type metadata, and the active state span.

## Control Flow
The control flow selects a generator type from the provided state size, seeds or reseeds the state array, updates the front/rear pointers, and returns numbers by advancing the selected recurrence. Error cases consistently return `-1` when buffers or state sizes are invalid.

## Dependencies
Direct includes: `limits.h`, `stdlib.h`, `generate-random.h`. The implementation depends only on standard headers plus the sibling compatibility header; it intentionally avoids libc `random` symbols by providing its own prefixed entry points.

## Integration Points
It is a shared helper consumed by sibling files in the `generate-random` test family, not a standalone executable test. The three files together form a small library inside the testsuite; other compatibility tests can include the header and link against these prefixed symbols without colliding with system libc.

## Risks
The generator logic manipulates raw state pointers and encoded state metadata, so off-by-one or invalid-size bugs would silently desynchronize the stream across tests.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. The driver-side success path is an explicit zero exit status or zero return from `main`.
