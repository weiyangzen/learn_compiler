# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/struct_1_1024.c

## Purpose
This file is a thin runtime wrapper that reruns the `struct_1_128.c` aggregate-PCS test body at `1024` SVE bits. Its purpose is not to add new logic, but to prove that the same aggregate-passing expectations hold when the fixed-size SVE members become materially larger.

## Important APIs/Data Structures
The file itself contains only DejaGNU target selection, the `-msve-vector-bits` setting, and `#include "struct_1_128.c"`. The important APIs and data structures therefore come from the included base file: `struct pst1`, the `ASM_FUNCTION` stubs, `CLEANSE`, and the abort-based validators.

## Control Flow
Control flow is entirely inherited from the included source. At build time this wrapper changes the active fixed SVE width; at runtime it executes the same producer, passthrough, and validator sequence as the 128-bit version.

## Dependencies
Dependencies are the included listed file `struct_1_128.c`, `struct.h` through that include chain, and hardware support for `aarch64_sve1024_hw`. Includes seen directly here: struct_1_128.c. Directives: { dg-do run { target { aarch64_sve1024_hw } } }; { dg-options "-msve-vector-bits=1024" }

## Integration Points
The integration point is deliberate width retesting. GCC must keep its aggregate classification and `.variant_pcs` interoperability correct when every fixed-size SVE field in `struct pst1` expands from 128 bits to the selected width.

## Risks
Because this file delegates all logic to another translation-unit body, the main risk is silent drift between the wrapper’s target requirements and the assumptions baked into the included base. Any future split of the base test would require the wrappers to track it carefully.

## Test/Build Signals
Test signals are runtime execution on `aarch64_sve1024_hw` with `-msve-vector-bits=1024` and the full abort-based validation inherited from `struct_1_128.c`. File directives: { dg-do run { target { aarch64_sve1024_hw } } }; { dg-options "-msve-vector-bits=1024" }

