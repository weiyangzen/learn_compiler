# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/intrinsic_required_ext-6.c

## Purpose
This diagnostic compile test ensures an intrinsic is rejected when the required ISA extension is absent from `-march`. It protects both availability gating and the wording of the user-visible diagnostic.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vaesef_vs_u32mf2_u32m1`. Key vector/data types: `vuint32m1_t`, `vuint32mf2_t`.

## Control flow
Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gc -mabi=lp64d -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. These files integrate with the intrinsic header feature-gating layer and therefore act as a contract test for user-visible diagnostics and predefined macros.

## Risks
These tests guard user-facing contracts, so even harmless-looking macro or diagnostic wording changes can break them and should be treated deliberately.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gc -mabi=lp64d -O3`. Expected diagnostics: `built-in function '__riscv_vaesef_vs_u32mf2_u32m1\(dest, op_1, vl\)' requires the 'zvkned' ISA extension`.
