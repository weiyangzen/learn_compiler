# Research: sources/gcc/gcc/config/arm/arm-opts.h

## Purpose
This header defines ARM target option enums used by GCC’s ARM backend and option-processing code. It is a compact policy file that gives names and stable values to ABI, floating-point, TLS, thread-pointer, and stack-protector configuration choices.

## Important APIs/Data Structures
- `enum arm_fp16_format_type`
  - includes explicit numeric mapping for `Tag_ABI_FP_16bit_format`
  - values: `DEFAULT`, `NONE`, `IEEE`, `ALTERNATIVE`
- `enum arm_abi_type`
  - `APCS`, `ATPCS`, `AAPCS`, `AAPCS_LINUX`
- `enum float_abi_type`
  - `SOFT`, `SOFTFP`, `HARD`
- `enum arm_tp_type`
  - thread-pointer access policy such as `TP_AUTO`, `TP_TPIDRURW`, `TP_TPIDRURO`
- `enum arm_tls_type`
  - `TLS_GNU`, `TLS_GNU2`
- `enum stack_protector_guard`
  - `SSP_TLSREG`, `SSP_GLOBAL`

## Control Flow
- There is no runtime control flow in this file.
- The enums are consumed by option parsing, target-state initialization, ABI attribute generation, and code-generation decisions elsewhere in the ARM backend.
- The notable control-flow implication is numeric stability for `arm_fp16_format_type`, where comments explicitly tie enum values to external ABI attribute encoding.

## Dependencies
- Includes:
  - `arm-flags.h`
  - `arm-isa.h`
  - `arm-cpu.h`
- The file itself does not implement parsing; it is a shared definition point for components that need consistent target-option identifiers.

## Integration Points
- Option handlers and backend decision code use these enums to branch on selected ABI and ISA policies.
- The FP16 format enum integrates with ARM ELF attribute emission because its values correspond to `Tag_ABI_FP_16bit_format`.
- TLS, thread-pointer, and stack-protector selections feed code sequences generated later in ARM backend implementation files.

## Risks
- Numeric-value drift is the highest-risk issue for `arm_fp16_format_type` because external ABI metadata depends on the exact values.
- These enums are global backend contracts. Adding or reordering values can break switch statements, serialized option state, or target attribute emission elsewhere.
- The file is intentionally minimal, so misuse tends to happen in consumers that assume a default policy without handling all enum cases.

## Test/Build Signals
- Header guard `ARM_OPTS_H` prevents duplicate definitions.
- The targeted comments about ABI numbering and guard-source of stack canaries are strong signals that this header participates in externally visible behavior, not just internal bookkeeping.
- Build failures from incomplete switches or mismatched forward declarations in consuming code are the main early-warning signal after edits here.
