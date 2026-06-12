# Research: sources/gcc/libbacktrace/configure.ac

## Purpose
`configure.ac` is the Autoconf entry point for `libbacktrace`. Its job is to detect platform capabilities, compiler/linker features, object-file format support, allocator and file-view strategy, threading primitives, compression support, and test-tool availability, then export those decisions into generated files such as `config.h`, `Makefile`, and `backtrace-supported.h`.

## Important APIs/Data Structures
- Autoconf/Automake macros drive the file: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_HEADER`, `AM_INIT_AUTOMAKE`, `LT_INIT`, `AC_SUBST`, `AM_CONDITIONAL`, `AC_DEFINE`, `AC_CHECK_FUNC`, `AC_CHECK_HEADERS`, `AC_CHECK_LIB`, `AC_COMPILE_IFELSE`, `AC_LINK_IFELSE`, `AC_RUN_IFELSE`, and `AC_CACHE_CHECK`.
- Key substituted build variables include `BACKTRACE_FILE`, `FORMAT_FILE`, `VIEW_FILE`, `ALLOC_FILE`, `EXTRA_FLAGS`, `WARN_FLAGS`, `PIC_FLAG`, `CET_HOST_FLAGS`, `PTHREAD_CFLAGS`, `CLOCK_GETTIME_LINK`, `BACKTRACE_SUPPORTED`, `BACKTRACE_SUPPORTS_DATA`, `BACKTRACE_SUPPORTS_THREADS`, and `BACKTRACE_USES_MALLOC`.
- Key generated preprocessor signals include `HAVE_GETIPINFO`, `HAVE_SYNC_FUNCTIONS`, `HAVE_ATOMIC_FUNCTIONS`, `BACKTRACE_ELF_SIZE`, `BACKTRACE_XCOFF_SIZE`, `HAVE_DL_ITERATE_PHDR`, `HAVE_LOADQUERY`, `HAVE_FCNTL`, `HAVE_GETEXECNAME`, `HAVE_KERN_PROC`, `HAVE_KERN_PROC_ARGS`, `HAVE_CLOCK_GETTIME`, `HAVE_ZLIB`, `HAVE_ZSTD`, and `HAVE_LIBLZMA`.

## Control Flow
- Initialization sets canonical host/target data, enables system extensions, configures libtool, and handles the GCC in-tree `with_target_subdir` mode specially.
- Unwind support is detected first. In an in-tree GCC build it assumes unwind support exists; otherwise it probes `unwind.h` and `_Unwind_Backtrace` to choose between normal backtrace objects and `nounwind.lo`.
- Compiler flags are probed next. The script conditionally enables `-funwind-tables`, `-frandom-seed=...`, warnings, optional `-Werror`, PIE/PIC host modes, and CET-related flags.
- Threading and atomic support are detected through link tests for `__sync` and `__atomic` builtins, which feed both compile-time defines and `BACKTRACE_SUPPORTS_THREADS`.
- Output file format is determined by compiling a probe object and passing it through `filetype.awk`; that result selects `elf.lo`, `macho.lo`, `pecoff.lo`, `xcoff.lo`, or `unknown.lo`, and also controls ELF/XCOFF size macros and whether data-symbol support is available.
- File access strategy is then chosen: `mmapio.lo` plus `mmap.lo` when mmap and anonymous mappings are available, otherwise `read.lo` plus `alloc.lo`.
- Runtime/platform helpers are probed afterward: `dl_iterate_phdr`, Mach-O headers, AIX `loadquery`, Windows headers, `fcntl`, `strnlen`, `getpagesize`, `lstat`, `readlink`, `getexecname`, `_pgmptr`, `sysctl` constants, and `clock_gettime`.
- Test and debug-info tooling probes follow: `-pthread`, `-gdwarf-5`, zlib/zstd/lzma libraries, linker compression/build-id support, `objcopy`, `readelf`, `dsymutil`, `nm`, `xz`, `comm`, and whether the platform can execute test binaries natively.
- Final configuration emits `Makefile`, `backtrace-supported.h`, and a helper shell script, with a post-processing hook that patches freshly generated multilib makefiles when configured as a GCC target library.

## Dependencies
- Depends on Autoconf, Automake, Libtool, and GCC-specific macros such as `AM_ENABLE_MULTILIB`, `GCC_CET_FLAGS`, `GCC_CET_HOST_FLAGS`, `GCC_CHECK_UNWIND_GETIPINFO`, `GCC_HEADER_STDINT`, and `ACX_PROG_CC_WARNING_OPTS`.
- Depends on helper files in the same subtree, notably `backtrace.h`, `filetype.awk`, `Makefile.am`, and templates used by `AC_CONFIG_FILES`.
- External tool dependencies are optional but materially affect coverage: `dwz`, `objcopy`, `readelf`, `dsymutil`, `nm`, `xz`, `comm`, and compression libraries.

## Integration Points
- The selected object lists and defines determine which implementation files are built and which code paths are compiled elsewhere in `libbacktrace`.
- `backtrace-supported.h` is a direct consumer-facing integration artifact used by tests and library clients to know whether backtracing, data-symbol lookup, threads, or malloc-backed allocation are supported.
- The `NATIVE` conditional and tool-detection conditionals gate which tests and debuginfo workflows can run in the build system.
- GCC in-tree configuration is a distinct integration mode, with multilib and target-subdir logic that changes assumptions and suppresses some runtime link probes.

## Risks
- This file centralizes many platform decisions, so an incorrect probe can silently select the wrong implementation object or disable a feature that the runtime code expects.
- Cross-compilation and GCC in-tree builds deliberately skip or approximate some link/run tests; those fallbacks reduce accuracy in exchange for buildability.
- The object-file format decision depends on the compiled probe object and `filetype.awk`; if that detection fails, the build drops to `unknown.lo` and marks backtrace support unavailable.
- Tool-based debug-info features are heavily conditional. Missing `objcopy`, `readelf`, compression libraries, or linker options can leave parts of the tests or debug-section workflows unexercised.

## Test/Build Signals
- `AC_RUN_IFELSE` populates the `NATIVE` conditional, which is an explicit signal for whether the testsuite can run on the current build host.
- The file probes support for `-gdwarf-5`, compressed debug sections, build IDs, and separate debug-link tooling, which signals whether advanced debug-info tests should be expected to pass.
- `HAVE_PTHREAD`, `HAVE_DWARF5`, `HAVE_ZLIB`, `HAVE_ZSTD`, `HAVE_LIBLZMA`, `HAVE_OBJCOPY_DEBUGLINK`, `USE_DSYMUTIL`, and `HAVE_MINIDEBUG` are build-system signals that likely toggle specific tests or fixtures.
