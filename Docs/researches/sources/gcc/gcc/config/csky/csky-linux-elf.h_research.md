# Research: sources/gcc/gcc/config/csky/csky-linux-elf.h

## Purpose
This header defines the Linux ELF runtime/toolchain configuration for C-SKY GCC targets. It specializes startup files, linker behavior, sysroot suffix selection, profiling hooks, cache flushing support, and Linux-only feature toggles for C-SKY systems targeting glibc/Linux rather than bare metal.

## Important APIs/data structures
- Startup/termination specs:
  `STARTFILE_SPEC` and `ENDFILE_SPEC` choose `crt1.o`/`Scrt1.o`, `crti.o`, `crtbegin*.o`, `crtend*.o`, and `crtn.o` depending on `shared`, `pie`, and `static`.
- Driver/assembler specs:
  `CC1_SPEC` handles endianness and profiling;
  `ASM_SPEC` forwards the same core architecture/extension switches as the bare-metal header.
- Dynamic linker and sysroot controls:
  `GLIBC_DYNAMIC_LINKER`,
  optional `SYSROOT_SUFFIX_SPEC` under `CSKY_ENABLE_MULTILIB`,
  and `LINUX_TARGET_LINK_SPEC` / `LINK_SPEC`.
- Library/link policy:
  `LIB_SPEC` adds `-lpthread` conditionally and links `-lc` plus optional `-lcc-rt`.
- OS builtin hook:
  `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- PIC/static init helper:
  `CRT_CALL_STATIC_FUNCTION` emits inline assembly for invoking static constructors in PIC mode.
- Profiling support:
  `FUNCTION_PROFILER`, `SAVE_LR`, `NO_PROFILE_COUNTERS`.
- Cache/atomic feature macros:
  `CLEAR_INSN_CACHE`,
  optional `cacheflush` declaration under `IN_LIBGCC2`,
  `HAVE_sync_compare_and_swapqi/hi/si`.
- Environment selector:
  `TARGET_CSKY_LINUX` is set to `1`.

## Control flow
- The build-driver control flow is spec-driven:
  `STARTFILE_SPEC` branches on `shared`, `pie`, and `static` to choose Linux CRT objects;
  `LINUX_TARGET_LINK_SPEC` branches on `static`, `shared`, `rdynamic`, and endianness to form the final linker command, including the dynamic linker path when applicable;
  `SYSROOT_SUFFIX_SPEC` branches on endianness, CPU family, and float ABI to select multilib sysroot subdirectories.
- Preprocessor control flow is exposed through `CPP_SPEC` and `TARGET_OS_CPP_BUILTINS()`, enabling POSIX and thread-related macros plus GNU user OS builtins.
- Runtime helper flow appears in macros rather than functions:
  `CRT_CALL_STATIC_FUNCTION` defines how PIC startup code calls static functions using GOT-relative assembly;
  `CLEAR_INSN_CACHE` routes `__clear_cache`-style behavior to Linux `cacheflush`.
- Atomic capability signaling is entirely declarative: the file defines `HAVE_sync_compare_and_swap*` so GCC emits the corresponding builtins/macros even though the operations are implemented as library functions instead of instruction patterns.

## Dependencies
- Depends on GCC's spec-string machinery, Linux user-target helper macros such as `GNU_USER_DYNAMIC_LINKER` and `GNU_USER_TARGET_OS_CPP_BUILTINS`, and toolchain support for glibc/Linux CRT objects and shared-link semantics.
- Depends on Linux system interfaces for instruction-cache flushing through `cacheflush`, especially when libgcc2 builds `__clear_cache`.
- Assumes surrounding C-SKY backend files provide instruction selection and ABI handling consistent with the multilib directories and float/endian variants this header selects.

## Integration points
- Integrates with GCC's Linux target layer through dynamic-linker configuration, OS builtins, PIE/shared startup files, and profiling hooks.
- Integrates with multilib layout via `SYSROOT_SUFFIX_SPEC`, mapping command-line CPU/ABI choices to sysroot directory suffixes.
- Integrates with libgcc/runtime startup by providing `CRT_CALL_STATIC_FUNCTION` and `CLEAR_INSN_CACHE`.
- Integrates with atomic builtin exposure by declaring compare-and-swap availability macros even though implementation lives in libraries.
- Provides the primary compile-time distinction from bare-metal C-SKY by setting `TARGET_CSKY_LINUX 1`.

## Risks
- The dynamic linker path is assembled from float ABI and endianness flags. Any mismatch with actual glibc loader naming conventions will break dynamic executables at link or runtime.
- `SYSROOT_SUFFIX_SPEC` hardcodes multilib directory names such as `/ck807`, `/soft-fp`, and `/hard-fp`; those must match the installed sysroot layout exactly.
- `CRT_CALL_STATIC_FUNCTION` embeds hand-written assembly. Changes in PIC ABI, assembler syntax, or register conventions could silently break constructor calls.
- The file advertises atomic compare-and-swap support via `HAVE_` macros even though no instruction patterns exist. If the required library support is absent, builtin exposure can outpace actual runtime availability.
- Profiling support is also handwritten at the macro level and assumes `_mcount` plus `push lr` are correct for the targeted Linux ABI.

## Test/build signals
- Linux link tests should confirm correct selection among `crt1.o`, `Scrt1.o`, `crtbegin.o`, `crtbeginS.o`, and `crtbeginT.o` for normal, PIE, shared, and static builds.
- Multilib build or sysroot-resolution tests are high-signal because this file hardcodes suffix routing by CPU, endianness, and float ABI.
- Dynamic-link tests should verify the exact loader path emitted for combinations of `-mfloat-abi=hard` and `-mbig-endian`.
- Profiling, `__clear_cache`, and sync builtin smoke tests are useful because this header explicitly customizes those surfaces.
