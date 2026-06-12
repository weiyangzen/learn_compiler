# Research: sources/gcc/gcc/config/arm/bpabi.h

## Purpose
This header defines common ARM BPABI/AAPCS target defaults. It centralizes ABI, unwinding, linker, profiling, and C++ runtime policy used by BPABI-derived targets so OS-specific headers can layer on top of a consistent baseline.

## Important APIs/data structures
- ABI and policy macros: `ARM_DEFAULT_ABI`, `TARGET_BPABI`, `ARM_UNWIND_INFO`, `TARGET_DEFAULT`, `FLOAT_LIB_COMPARE_RETURNS_BOOL`, `TARGET_LIB_INT_CMP_BIASED`.
- Spec fragments: `TARGET_FIX_V4BX_SPEC`, `TARGET_FDPIC_ASM_SPEC`, `BE8_LINK_SPEC`, `SUBTARGET_EXTRA_ASM_SPEC`, `EABI_LINK_SPEC`, `BPABI_LINK_SPEC`, `LINK_SPEC`.
- C++/runtime hooks: `TARGET_BPABI_CPP_BUILTINS`, `TARGET_OS_CPP_BUILTINS`, `INIT_ARRAY_SECTION_ASM_OP`, `FINI_ARRAY_SECTION_ASM_OP`.
- Profiling hooks: `NO_PROFILE_COUNTERS`, `ARM_FUNCTION_PROFILER`, `PROFILE_HOOK`, `SUBTARGET_FRAME_POINTER_REQUIRED`.

## Control flow
Control is preprocessor-driven:
- Chooses default endianness via `TARGET_BIG_ENDIAN_DEFAULT`.
- Builds assembler and linker specs by concatenating fragment macros.
- Overrides init/fini section behavior to use arrays instead of legacy sections.
- Replaces the profiling hook with a `__gnu_mcount_nc` call sequence suitable for BPABI/EABI frames.

## Dependencies
- Depends on ARM target macros and spec infrastructure defined by surrounding GCC target headers.
- Assumes consumers provide or inherit symbols such as `MASK_INTERWORK`, `configure_default_options`, and generic ELF support.
- Interacts with assembler/linker support for BE8 and FDPIC.

## Integration points
- Used as a common base by Linux EABI, FreeBSD ARM, Fuchsia ELF, RTEMS, Symbian, and other ARM target headers in this subset.
- Shapes preprocessor builtins seen by C/C++ front ends and link specs seen by the driver.
- Influences libgcc/libstdc++ behavior through RTTI comparison and profiling policies.

## Risks
- Because many OS-specific headers override pieces of this file, ordering of includes and `#undef`/`#define` pairs is critical.
- Spec strings are brittle; a malformed fragment can break assembler or linker invocation in ways that only appear on target builds.
- The profiling override assumes the special `__gnu_mcount_nc` calling convention and stack behavior.

## Test/build signals
- Target driver and specs generation tests validate the assembled `ASM_SPEC` and `LINK_SPEC` results.
- EABI/BPABI compile and link tests should confirm init/fini array usage, unwinding format, and profiling stubs.
- Preprocessor builtin tests are useful for `__GXX_TYPEINFO_EQUALITY_INLINE=0` and related ABI-facing defines.
