# Research: sources/gcc/gcc/testsuite/gcc.target/mips/msa-builtins-err.c

## Purpose
Negative-test MSA builtin immediate constraints by passing out-of-range literals and requiring front-end diagnostics.

## Important APIs/Data Structures
Target builtins: `__builtin_msa_addvi_b`, `__builtin_msa_addvi_h`, `__builtin_msa_addvi_w`, `__builtin_msa_addvi_d`, `__builtin_msa_subvi_b`, `__builtin_msa_subvi_h`, `__builtin_msa_subvi_w`, `__builtin_msa_subvi_d`. (representative subset of 64 builtins used)
Defined entry points/helpers: `msa_add`, `msa_sub`, `msa_mini_u`, `msa_maxi_u`, `msa_clti_u`, `msa_clei_u`, `msa_mini_s`, `msa_maxi_s`, ....
Global state or fixtures: `v16i8_x`, `v16u8_x`, `v8i16_x`, `v8u16_x`, `v4i32_x`, `v4u32_x`.

## Control Flow
Each function consists of out-of-range builtin calls only. Successful testing means compilation fails with the expected diagnostics for every invalid immediate range.

## Dependencies
Headers: `msa.h`.
Target/ABI dependency is explicit in `dg-options`: `-mfp64 -mhard-float -mmsa -ffat-lto-objects`.

## Integration Points
Integration is mostly through standard runtime headers and the GCC target-builtin surface rather than local project code.
The effective target contract is encoded in the dg options: `-mfp64 -mhard-float -mmsa -ffat-lto-objects`.

## Risks
- Because it is a negative test, wording or range-check staging in diagnostics can cause failures even when the compiler still rejects invalid code.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mfp64 -mhard-float -mmsa -ffat-lto-objects" ; dg-error "must be a constant in range 0 to 31" ; dg-error "must be a constant in range 0 to 31" ; ....
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Expected build result is diagnostic emission for invalid source patterns, not successful code generation.
