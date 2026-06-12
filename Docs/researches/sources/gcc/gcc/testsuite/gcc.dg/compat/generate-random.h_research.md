# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/generate-random.h

## Purpose
Declares the private random-state structure and the standalone random API used by compatibility tests that need deterministic pseudo-random data without relying on the host libc symbols.

## Important APIs/Data Structures
Locally defined aggregate types include `generate_random_data`. The file mainly works through extern entry points such as `generate_srandom`, `generate_initstate`, `generate_setstate`, `generate_random`, `generate_random_r`, `generate_srandom_r`, `generate_initstate_r`, `generate_setstate_r`.

## Control Flow
This header has no execution path. It defines the state layout and the public entry points that the two implementation files divide between reentrant primitives and global-state wrappers.

## Dependencies
This file has no textual includes of its own. The implementation depends only on standard headers plus the sibling compatibility header; it intentionally avoids libc `random` symbols by providing its own prefixed entry points.

## Integration Points
It is a shared helper consumed by sibling files in the `generate-random` test family, not a standalone executable test. The three files together form a small library inside the testsuite; other compatibility tests can include the header and link against these prefixed symbols without colliding with system libc.

## Risks
The generator logic manipulates raw state pointers and encoded state metadata, so off-by-one or invalid-size bugs would silently desynchronize the stream across tests.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
