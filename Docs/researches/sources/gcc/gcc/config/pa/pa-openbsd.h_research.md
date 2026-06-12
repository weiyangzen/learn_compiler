# Research: sources/gcc/gcc/config/pa/pa-openbsd.h

## Purpose
This header configures the PA backend for OpenBSD. It applies OpenBSD predefines, ELF/GAS-style assembly conventions, OpenBSD-specific linker and CRT specs, common/local symbol emission hooks, and OpenBSD's core type definitions.

## Important APIs/data structures
- Preprocessing and profiling: `TARGET_OS_CPP_BUILTINS`, `NO_DEFERRED_PROFILE_COUNTERS`.
- Output conventions: `STRING_ASM_OP`, section directives, `LOCAL_LABEL_PREFIX "."`, ELF-style address-vector macros, `ASM_DECLARE_FUNCTION_NAME`.
- External and common symbol hooks: `ASM_OUTPUT_EXTERNAL_LIBCALL`, `ASM_OUTPUT_ALIGNED_COMMON`, `ASM_OUTPUT_ALIGNED_LOCAL`.
- Type overrides: `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, `WINT_TYPE`.
- Link/start/end specs: `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`.
- Capability flags: `OBSD_HAS_CORRECT_SPECS`, `HAVE_ENABLE_EXECUTE_STACK`, `TARGET_GAS`.

## Control flow
Assembler-output control flow mirrors the Linux/NetBSD ELF style, but OpenBSD additionally redirects aligned common/local symbol emission to `pa_asm_output_aligned_common` and `pa_asm_output_aligned_local`. Driver flow chooses `__start`, `crtbegin`/`crtbeginS`, `crtend`/`crtendS`, and the OpenBSD runtime loader path.

## Dependencies
- Depends on `OPENBSD_OS_CPP_BUILTINS`, PA symbol helpers like `pa_encode_label`, and PA common/local BSS helpers declared in `pa-protos.h`.
- Assumes GAS and OpenBSD runtime linker conventions.

## Integration points
- Reuses the PA ELF-style label strategy but adds BSS/common emission hooks that map directly to PA backend helper functions.
- Connects OpenBSD CRT/startup conventions to the generic PA code generator.

## Risks
- Misconfigured common/local symbol output can change section placement or alignment for uninitialized objects.
- The explicit runtime-loader path and start/end files are platform contracts; drift would fail at link or load time.

## Test/build signals
- Signals include correct OpenBSD predefined macros, successful emission of aligned common/local symbols, and correct static/shared startup object selection.
- Type ABI tests should confirm `wchar_t` and `wint_t` match OpenBSD headers.
