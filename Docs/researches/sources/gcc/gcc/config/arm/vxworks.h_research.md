# Research: sources/gcc/gcc/config/arm/vxworks.h

## Purpose
This header configures ARM targets for the VxWorks runtime environment. It defines VxWorks-specific preprocessor builtins, specs, profiling, section-layout constraints, stack-check settings, and linkage to the LLVM-based runtime environment.

## Important APIs/data structures
- Builtin and option hooks: `MAYBE_TARGET_BPABI_CPP_BUILTINS`, `TARGET_OS_CPP_BUILTINS`, `SUBTARGET_OVERRIDE_OPTIONS`, `SUBTARGET_CPP_SPEC`, `CC1_SPEC`.
- Assembler/linker specs: `VXWORKS_ENDIAN_SPEC`, `MAYBE_ASM_ABI_SPEC`, `SUBTARGET_EXTRA_ASM_SPEC`, `LINK_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`.
- ABI/layout/runtime macros: `DEFAULT_STRUCTURE_SIZE_BOUNDARY`, `ARM_OFFSETS_MUST_BE_WITHIN_SECTIONS_P`, `TARGET_DEFAULT_WORD_RELOCATIONS`, `STACK_CHECK_STATIC_BUILTIN`, `STACK_CHECK_PROTECT`, `TARGET_ENDIAN_DEFAULT`.
- Environment/library identity: `VXWORKS_PERSONALITY`, `VXWORKS_EXTRA_LIBS_RTP`.

## Control flow
- `TARGET_OS_CPP_BUILTINS` emits `ARMEB`/`ARMEL` and selects `_VX_CPU=<...>` based on target architecture predicates such as `arm_arch_xscale`, `arm_arch8`, `arm_arch7`, `arm_arch6`, `arm_arch5t`, `arm_arch4`, and `TARGET_THUMB`.
- Adds VxWorks OS builtins and optionally BPABI builtins.
- Disables function reordering for non-RTP mode because `.text.hot` and `.text.unlikely` sections interact poorly with the kernel loader.
- Restricts relocation addends within sections and sets stack-probing protection.

## Dependencies
- Depends on many VxWorks support macros such as `VXWORKS_OS_CPP_BUILTINS`, `VXWORKS_LINK_SPEC`, `VXWORKS_LIB_SPEC`, and `VXWORKS_FUNCTION_PROFILER`.
- Uses ARM architecture predicate globals and possibly BPABI support.
- Assumes the VxWorks ARM environment links against `libllvm.a` for `__aeabi_memcpy4`.

## Integration points
- Driver, preprocessor, and linker behavior for VxWorks ARM targets.
- RTP/kernel-mode differences via `CC1_SPEC` and stack-check settings.
- Runtime linkage identity through the `llvm` personality and extra RTP library.

## Risks
- Architecture-to-`_VX_CPU` mapping is branchy and easy to desynchronize from supported CPUs.
- The relocation-within-section rule is a strict loader contract; breaking it can produce non-obvious load failures.
- Linking against `-lllvm` is a strong platform assumption.

## Test/build signals
- Preprocessor tests should validate `_VX_CPU`, `ARMEB`/`ARMEL`, and VxWorks builtins.
- Specs tests should cover endian, ABI, RTP vs non-RTP, and no-function-reorder behavior.
- Link tests should confirm `-lllvm` appears in RTP builds and relocation constraints remain respected.
