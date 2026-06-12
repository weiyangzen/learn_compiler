# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/struct_2_2048.c

## Purpose
This wrapper reruns the large `struct_2_128.c` aggregate ABI battery at `2048` fixed SVE bits. The purpose is to keep the same nested-structure and alignment coverage while changing the concrete size of every fixed-size SVE field.

## Important APIs/Data Structures
The file itself only selects the target and includes `struct_2_128.c`. The substantive APIs and data structures therefore come from the included base: multiple `pst*` structures, `.variant_pcs` asm producers and passthroughs, and abort-driven validators.

## Control Flow
Control flow is inherited wholesale from the included file. The only local behavior change is the chosen vector width, which changes layout, offsets, and register-pressure conditions for the same logical aggregate scenarios.

## Dependencies
Dependencies are the included listed file `struct_2_128.c`, `struct.h` via that include chain, and the runtime target `aarch64_sve2048_hw`. Includes seen directly here: struct_2_128.c. Directives: { dg-do run { target { aarch64_sve2048_hw } } }; { dg-options "-msve-vector-bits=2048" }

## Integration Points
These wrappers integrate width retesting with the large aggregate ABI matrix. They ensure GCC does not only classify the 128-bit case correctly, but also the significantly larger 256- through 2048-bit forms.

## Risks
The risk is mostly maintenance drift: because the file delegates to another translation-unit body, any change to the base test assumptions or to target availability must be reflected in every wrapper. A width-specific backend issue can also surface only here even though the source logic is shared.

## Test/Build Signals
Test signals are runtime execution on `aarch64_sve2048_hw` with `-msve-vector-bits=2048` and the full abort suite inherited from `struct_2_128.c`. File directives: { dg-do run { target { aarch64_sve2048_hw } } }; { dg-options "-msve-vector-bits=2048" }

