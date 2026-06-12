# Research: sources/gcc/gcc/config/aarch64/aarch64-vxworks.h

## Purpose
This header specializes the GCC AArch64 target configuration for VxWorks. It overrides generic subtarget hooks and spec macros so that driver behavior, predefined macros, stack-check settings, runtime personality, and register conventions match the VxWorks AArch64 environment.

## Important APIs/Data Structures
- Macro overrides redefine target-driver integration points:
  - `SUBTARGET_OVERRIDE_OPTIONS`
  - `LINK_SPEC`
  - `LIB_SPEC`
  - `STARTFILE_SPEC`
  - `ENDFILE_SPEC`
  - `CPP_SPEC`
  - `CC1_SPEC`
  - `CC1PLUS_SPEC`
  - `FUNCTION_PROFILER`
- `TARGET_OS_CPP_BUILTINS()` is redefined to emit endianness-specific `ARMEB` or `ARMEL`, define the `CPU=ARMARCH8A` style VxWorks macro using `VX_CPU_PREFIX`, and then delegate to `VXWORKS_OS_CPP_BUILTINS()`.
- Stack checking is configured with `STACK_CHECK_STATIC_BUILTIN` and `STACK_CHECK_PROTECT 16384`.
- `VXWORKS_PERSONALITY` is forced to `"llvm"`.
- Register convention overrides set `STATIC_CHAIN_REGNUM` to `9` and declare `TARGET_OS_USES_R18`.

## Control Flow
The file is almost entirely compile-time configuration, but one macro contains real runtime-preprocessor branching:

1. GCC includes this header as part of selecting the AArch64 VxWorks subtarget.
2. Existing generic target macros are undefined and replaced with VxWorks-specific compositions.
3. When predefined macros are emitted, `TARGET_OS_CPP_BUILTINS()` checks `TARGET_BIG_END` and defines `ARMEB` or `ARMEL`, defines the VxWorks CPU macro, and then calls the common VxWorks builtin hook.
4. Backend code relying on static-chain register choice or fixed-register policy observes the VxWorks-specific `STATIC_CHAIN_REGNUM` and `TARGET_OS_USES_R18`.

The most important semantic decision is the explicit avoidance of register 18 because VxWorks reserves it as the TCB pointer.

## Dependencies
- Depends on many externally defined VxWorks and AArch64 macros:
  - `VXWORKS_OVERRIDE_OPTIONS`
  - `VXWORKS_LINK_SPEC`, `VXWORKS_LIB_SPEC`, `VXWORKS_STARTFILE_SPEC`, `VXWORKS_ENDFILE_SPEC`
  - `VXWORKS_ADDITIONAL_CPP_SPEC`, `VXWORKS_CC1_SPEC`, `VXWORKS_FUNCTION_PROFILER`, `VXWORKS_OS_CPP_BUILTINS`
  - `AARCH64_ERRATA_LINK_SPEC`, `AARCH64_ERRATA_COMPILE_SPEC`
  - `TARGET_BIG_END`, `builtin_define`, and `VX_CPU_PREFIX`
- The comment references `aarch64_conditional_register_usage`, indicating that downstream backend code interprets `TARGET_OS_USES_R18`.

## Integration Points
- Integrates the generic AArch64 backend with the VxWorks driver/runtime environment.
- Combines VxWorks-specific specs with AArch64 errata specs, so both OS integration and processor workaround handling remain active.
- Influences preprocessor-visible target macros seen by user code and system headers.
- Alters calling-convention-related backend behavior by moving the static chain away from `R18`.

## Risks
- Macro override headers are brittle: if upstream generic spec macro names change, this file can silently stop overriding the intended behavior.
- The `R18` reservation is critical. Any inconsistency between `STATIC_CHAIN_REGNUM`, `TARGET_OS_USES_R18`, and backend register-usage code would create ABI or runtime corruption risks.
- Hardcoding `VXWORKS_PERSONALITY` to `"llvm"` reflects a toolchain assumption. If that environment changes, unwind/runtime integration could diverge.
- The stack-protection constant is configuration data embedded in the target header; incorrect values would affect stack checking behavior across all VxWorks AArch64 builds.

## Test/Build Signals
- Successful target configuration and driver builds confirm that all referenced VxWorks and AArch64 spec macros still exist.
- Preprocessor macro tests are useful here: verify `ARMEB` versus `ARMEL`, and the emitted `CPU=ARMARCH8A` definition under both endian modes.
- ABI-focused tests should cover nested functions or any feature using the static chain, ensuring register 9 is used and `R18` remains fixed for the OS TCB role.
- Link-driver smoke tests should confirm that VxWorks specs and AArch64 errata specs are both present in the final driver behavior.
