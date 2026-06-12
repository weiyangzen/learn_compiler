# Research: sources/gcc/libgcc/config/arm/cmse_nonsecure_call.S

## Purpose
Implements `__gnu_cmse_nonsecure_call`, the wrapper used for ARMv8-M CMSE non-secure calls. It saves callee-saved state, clears secure register contents, invokes a non-secure function with `blxns`, and restores state afterward.

## Important APIs/Data Structures
Exports `__gnu_cmse_nonsecure_call` and contains separate implementations for `__ARM_ARCH_8M_MAIN__` and `__ARM_ARCH_8M_BASE__`. The routine manages general-purpose callee-saved registers, optionally VFP/MVE registers `d8-d15`, FPSCR state, and APSR bits.

## Control Flow
On mainline M-profile cores, the function pushes callee-saved integer registers, mirrors `r4` into the secure registers to clear them, optionally saves and clears floating-point registers and FPSCR, clears APSR status bits, and performs `blxns r4`. On return it restores floating-point state if needed, pops the saved integer registers, and returns; the baseline path performs a reduced version appropriate for the smaller register set and lack of advanced FP handling.

## Dependencies
Depends on ARMv8-M CMSE support, `blxns`, optional hard-float ABI support, and architecture feature macros such as `__ARM_PCS_VFP`, `__ARM_FP`, and `__ARM_FEATURE_MVE`. It also incorporates an erratum mitigation sequence for `vlldm`.

## Integration Points
This routine is used by compiler-generated CMSE non-secure call veneers to ensure secure context does not leak sensitive register contents into non-secure world. It is part of the ARM security runtime rather than ordinary arithmetic libgcc support.

## Risks
This is security-critical code: failure to clear or restore registers correctly can leak secure data or corrupt caller state. The architecture- and ABI-specific branches are materially different, so testing one path does not validate the other.

## Test/Build Signals
Correct code generation for CMSE non-secure calls on both 8M Mainline and Baseline cores is the key build signal. Runtime tests should verify callee-saved restoration, FP register preservation when hard-float is enabled, and absence of secure-state leakage across `blxns`.
