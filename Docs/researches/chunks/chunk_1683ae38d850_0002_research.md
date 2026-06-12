# Chunk Research: chunk_1683ae38d850_0002

Source path: `sources/gcc/libatomic/configure`  
Line range: 9092-17929

## Scope And Role

This chunk is a generated Autoconf shell-script section for GCC's `libatomic` runtime library. It begins inside libtool compiler-flag setup, covers most of libtool's shared-library and dynamic-linker platform matrix, then transitions into `libatomic`-specific configure tests for target threading, target fragments, integer modes, atomic builtin availability, endian and word size, pthreads, symbol visibility, ifuncs, linker feature detection, symbol versioning, warning/CET flags, architecture conditionals, and the beginning of generated `config.status`.

The code is not an API implementation in the C/C++ sense. Its public surface is the configure-time contract: command-line options, cache variables, generated `confdefs.h` macros, Automake conditionals, substituted Makefile variables, generated files, and `config.status` actions. The chunk is generated from `configure.ac`, libtool M4 macros, GCC configury macros, and target fragments such as `configure.tgt`.

## APIs And Visible Entry Points

Important configure options and user-visible switches handled or used in this range include:

- `--enable-maintainer-mode`, setting `USE_MAINTAINER_MODE`, `MAINTAINER_MODE_TRUE`, and `MAINTAINER_MODE_FALSE`.
- `--enable-darwin-at-rpath`, used by the Darwin libtool branch to choose `@rpath/$soname` versus `$rpath/$soname` install names.
- `--enable-symvers`, accepting `yes`, `no`, `gnu*`, and `sun`, and selecting GNU, Sun, or disabled shared-library symbol versioning.
- `--with-gnu-ld`, feeding linker selection and GNU ld capability checks.
- `--enable-werror`, appending `-Werror` to `XCFLAGS` for GCC unless explicitly disabled.
- `--enable-cet`, accepting `yes`, `no`, and `auto`, and conditionally appending `-fcf-protection -mshstk`.
- `--with-gcc-major-version-only`, selecting whether the GCC base version used in filesystem paths is the full version or just the major component.

Generated or externally consumed outputs in this chunk include:

- Libtool configuration command registration through `ac_config_commands="$ac_config_commands libtool"`.
- `gstdint.h` generation registration through `ac_config_commands="$ac_config_commands gstdint.h"`.
- `ac_config_files` entries for `Makefile`, `testsuite/Makefile`, and `testsuite/libatomic-site-extra.exp`.
- `confdefs.h` macros such as `STDC_HEADERS`, `STRING_WITH_STRINGS`, `IFUNC_RESOLVER_ARGS`, `HAVE_FENV_H`, `HAVE_INT1`, `HAVE_INT2`, `HAVE_INT4`, `HAVE_INT8`, `HAVE_INT16`, the `HAVE_ATOMIC_*` feature macros, `WORDS_BIGENDIAN`, `AC_APPLE_UNIVERSAL_BUILD`, `WORDSIZE`, `HAVE_ATTRIBUTE_VISIBILITY`, `HAVE_ATTRIBUTE_DLLEXPORT`, `HAVE_ATTRIBUTE_ALIAS`, `HAVE_IFUNC`, and `LIBAT_GNU_SYMBOL_VERSIONING`.
- Automake conditionals for `ENABLE_DARWIN_AT_RPATH`, `PARTIAL_VXWORKS`, `LIBAT_BUILD_ASNEEDED_SOLINK`, `LIBAT_BUILD_VERSIONED_SHLIB`, `LIBAT_BUILD_VERSIONED_SHLIB_GNU`, `LIBAT_BUILD_VERSIONED_SHLIB_SUN`, `HAVE_IFUNC`, `ARCH_AARCH64_LINUX`, `ARCH_ARM_LINUX`, `ARCH_LOONGARCH`, `ARCH_I386`, and `ARCH_X86_64`.
- Libtool substitution variables such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_libdir_flag_spec`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `postinstall_cmds`, `finish_cmds`, `striplib`, and `old_striplib`.

The generated `config.status` script begins in this chunk. Its visible entry points are the standard `config.status` options `--help`, `--version`, `--config`, `--quiet`, `--debug`, `--recheck`, `--file`, and `--header`, plus target tags for `auto-config.h`, `default-1`, `depfiles`, `libtool`, `gstdint.h`, `Makefile`, `testsuite/Makefile`, and `testsuite/libatomic-site-extra.exp`.

## Control Flow

The opening section validates libtool compiler flags. It tests the PIC flag by compiling a small source with the candidate `lt_prog_compiler_pic`, compares warnings against known compiler boilerplate, and disables shared-library building if the PIC flag fails. It similarly tests the static-link flag by temporarily extending `LDFLAGS`, then verifies support for `-c -o` object output. If `-c -o` is unavailable and locks are needed, it tests hard-link locking and warns that parallel make may be unsafe.

The main libtool linker block initializes shared-library policy variables, decides whether to use GNU ld's interface, and fills `archive_cmds`, export-symbol commands, runtime path flags, hardcode behavior, old-archive derivation, and platform-specific library naming. The GNU ld branch handles ELF-like systems, Cygwin/MinGW, Darwin, AIX, Solaris, HP-UX, IRIX, OpenBSD, OS/2, and many SysV variants. The non-GNU linker branch provides native platform recipes for AIX, Darwin, FreeBSD, HP-UX, IRIX, Solaris, SunOS, SysV, and others. The result controls `ld_shlibs` and may set `can_build_shared=no`.

After linker command selection, the script decides whether `-lc` must be explicitly added when building shared libraries. For GCC-driven single-command archive recipes, it compiles a test object, runs the archive command with verbose flags, and greps the output for an implicit `-lc`.

Dynamic linker characteristics are then selected. For GCC, the script derives system library search paths from `-print-search-dirs` and `-print-multi-os-directory`, normalizes and deduplicates them, and then assigns per-OS `version_type`, `library_names_spec`, `soname_spec`, shared-library extension, runtime loader name, library path variables, install commands, and default dynamic search paths. Linux-like hosts also test whether `LD_LIBRARY_PATH` overrides `RUNPATH` by linking a test program with an rpath and checking `objdump -p`.

The hardcode strategy is computed from available rpath/runpath mechanisms. It chooses `relink`, `immediate`, or `unsupported`, and uses that to adjust `enable_fast_install`. Optional `dlopen` support is probed by platform: BeOS, Windows-like hosts, Cygwin, Darwin, HP-style `shl_load`, normal `dlopen`, `-ldl`, `-lsvld`, and `dld_link`. If `dlopen` is available, it can compile and run test programs that call `dlopen(0, ...)` and `dlsym` on `fnord` or `_fnord`, including a second static-link test when supported.

The libtool section finishes by selecting library stripping commands, reporting whether shared and static libraries will be built, applying AIX namespace rules, restoring the C compiler variables saved before libtool tag setup, and registering the `libtool` config command. Windows-like hosts get `lt_host_flags` for `-no-undefined` and an installation bindir.

The `libatomic` section starts with maintainer-mode and Darwin-at-rpath conditionals, records `libtool_VERSION=3:0:2`, and reads the GCC thread model from `$CC -v`. On AArch64 targets it tests support for `-march=armv8-a+lse` and records `enable_aarch64_lse`. It sources `${srcdir}/configure.tgt`, errors on `UNSUPPORTED`, and sets a partial VxWorks conditional. It writes the target-provided `IFUNC_RESOLVER_ARGS` macro and resets `CFLAGS` to disable fallback `__sync` library calls via `-fno-sync-libcalls`.

Header and integer-type checks follow. The script verifies ANSI C headers, whether `string.h` and `strings.h` can coexist, and which header should back generated `gstdint.h`. If standard integer headers are incomplete, it computes sizes of `void *`, `long`, `int`, `short`, and `char`, then derives fallback equivalents for `int8_t`, `int16_t`, `int32_t`, `int64_t`, and `intptr_t`.

For libatomic's implementation matrix, the script first tests GCC integer modes `QI`, `HI`, `SI`, `DI`, and `TI`, defining `HAVE_INT{1,2,4,8,16}` and appending supported byte sizes to `SIZES`. It then decides whether atomic builtin tests should link or only inspect assembly: link tests are used when linking is available and the host is Linux, uClinux, kFreeBSD GNU, or GNU. For each size 1, 2, 4, 8, and 16, it probes `__atomic_load_n` and `__atomic_store_n`, `__atomic_test_and_set`, `__atomic_exchange_n`, `__atomic_compare_exchange_n`, `__atomic_fetch_add` plus `__atomic_add_fetch`, and the wider fetch-op group covering add, sub, and, nand, xor, and or. Non-link tests compile `-O0 -S` and fail the feature if unresolved `__atomic_` calls remain in assembly.

The script determines endianness using several fallbacks: Apple universal-compiler architecture flags, `sys/param.h` byte-order macros, Solaris-style `<limits.h>` macros, object-file string probing for cross compiles, or a runtime union test for native builds. It defines `WORDS_BIGENDIAN` for big-endian targets, `AC_APPLE_UNIVERSAL_BUILD` for universal builds, and errors if endianness remains unknown. It also computes `WORDSIZE` from GCC's `mode(word)`.

Threading and export checks come next. If `config_path` includes `posix`, it first tries to compile and link a pthread program with `-pthread`, then falls back to `-lpthread`, and errors if neither works. It probes hidden visibility, `dllexport`, symbol aliases, and, when `try_ifunc=yes`, the `ifunc` attribute. Results become both preprocessor macros and Automake conditionals.

The linker feature section locates `ld`, determines whether it is GNU ld, detects gold, mold, and Wild linkers, extracts an encoded version number, detects `--as-needed`, and sets `OPT_LDFLAGS=-Wl,-O1` for GNU ld. There is a dormant `--gc-sections` test gated by `with_gnu_ld=notbroken`, so it normally does not run when `with_gnu_ld=yes`. Symbol versioning is then normalized from `yes` to `gnu`, `sun`, or `no` based on shared-library builds, linker type, Solaris target OS, shared `libgcc_s`, and GNU ld minimum version `21400`.

The tail writes and updates the configure cache, handles warning and CET flags, filters `tmake_file` entries to files that exist under `config/`, sets architecture conditionals from `ARCH`, `config_path`, and `WORDSIZE`, computes the GCC base version filter, records generated config files, writes the cache again, validates required Automake conditionals, and starts creating `config.status`. The `config.status` body initializes portable shell helpers, records configuration metadata, handles command-line options and recheck mode, writes init commands, serializes libtool and `gstdint.h` state into quoted shell variables, maps target tags to files/commands, creates temporary directories, and starts the file/header generation machinery. The chunk ends while `config.status` is still writing the `CONFIG_HEADER` handling logic.

## State And Data

This chunk mutates a large configure-time state surface:

- Libtool build capability state: `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`, `lt_cv_prog_compiler_pic_works`, `lt_cv_prog_compiler_static_works`, `lt_cv_prog_compiler_c_o`, `need_locks`, `can_build_shared`, `ld_shlibs`, `enable_shared`, `enable_static`, and `enable_fast_install`.
- Libtool linker recipes and policies: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `archive_cmds_need_lc`, `allow_undefined_flag`, `no_undefined_flag`, `whole_archive_flag_spec`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `library_names_spec`, `soname_spec`, `version_type`, `postinstall_cmds`, `finish_cmds`, `sys_lib_search_path_spec`, and `sys_lib_dlsearch_path_spec`.
- Cache variables: many `lt_cv_*`, `ac_cv_*`, `gcc_cv_*`, and `libat_cv_*` entries are read and written, including header checks, linker checks, atomic builtin probes, integer sizes, endian status, and attribute support.
- Compiler/linker flags: `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `XCFLAGS`, `XPCFLAGS`, `SECTION_LDFLAGS`, `OPT_LDFLAGS`, `CET_FLAGS`, and temporary saved copies such as `save_CFLAGS`, `save_LDFLAGS`, and `save_LIBS`.
- Target-derived state from `configure.tgt`: `ARCH`, `config_path`, `tmake_file`, `try_ifunc`, `IFUNC_RESOLVER_ARGS`, `UNSUPPORTED`, `partial_libatomic`, and related target fragment choices.
- Generated feature state: `SIZES`, `acx_cv_header_stdint`, fallback integer type names, `target_thread_file`, `enable_aarch64_lse`, `enable_symvers`, `libat_shared_libgcc`, `libat_ld_asneeded`, and architecture conditionals.
- Output generation state: `ac_config_commands`, `ac_config_files`, `CONFIG_STATUS`, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`, `confdefs.h`, `confcache`, substitution variables, and temporary `config.status` helper scripts.

Temporary build artifacts are repeatedly created and removed as `conftest.$ac_ext`, `conftest.$ac_objext`, `conftest$ac_exeext`, `conftest.err`, `conftest.s`, `conftest.so`, `conftest.c`, `conftest.exp`, and subdirectories such as `conftest/out`.

## Dependencies

The chunk depends on Autoconf shell helpers and variables defined earlier in `configure`, including `$as_echo`, `$as_echo_n`, `as_fn_error`, `as_fn_append`, `as_fn_c_try_compile`, `as_fn_c_try_link`, `as_fn_c_try_run`, `as_fn_c_compute_int`, `ac_fn_c_check_func`, `ac_fn_c_check_type`, `ac_fn_c_check_header_mongrel`, compiler command templates, source and build directory variables, host/build/target canonical triplets, and cache-file handling.

It depends on standard toolchain programs and tool variables: `$CC`, `$CPP`, `$LD`, `$NM`, `$AR`, `$RANLIB`, `$STRIP`, `$OBJDUMP`, `$SED`, `$GREP`, `$EGREP`, `$AWK`, `$SHELL`, `dump`, `strings`, `sort`, `uniq`, `diff`, `grep`, `sed`, `awk`, `tr`, `expr`, `basename`, `dirname`, `mktemp`, `mkdir`, `mv`, `rm`, and platform tools such as Darwin `dsymutil` or AIX `dump` when relevant.

It also depends on generated or repository-local inputs outside this chunk:

- `${srcdir}/configure.tgt`, which supplies libatomic target configuration.
- `config/$f` target makefile fragments named by `tmake_file`.
- Template files for `Makefile`, `testsuite/Makefile`, `testsuite/libatomic-site-extra.exp`, `auto-config.h`, libtool, and `gstdint.h`.
- Compiler support for GCC extensions used in probes, including `__attribute__((mode(...)))`, `__attribute__((visibility))`, `__attribute__((dllexport))`, `__attribute__((alias))`, `__attribute__((ifunc))`, inline `asm`, and `__atomic_*` builtins.
- Platform headers and libraries such as `stdlib.h`, `stdarg.h`, `string.h`, `float.h`, `strings.h`, `stdint.h`, `inttypes.h`, `sys/types.h`, `sys/inttypes.h`, `fenv.h`, `pthread.h`, `dlfcn.h`, `libdl`, `libdld`, `libsvld`, `pthread`, and `libgcc_s`.

## Risks And Edge Cases

- The chunk starts midstream after earlier libtool compiler-flag initialization. Variables such as `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_simple_compile_test_code`, `compiler`, `pic_mode`, `enable_shared`, and `need_locks` are assumed to be correctly initialized before line 9092.
- Many tests distinguish real compiler errors from ignorable boilerplate by comparing stderr against saved boilerplate output. Toolchains that emit localized, reordered, or extra diagnostics can cause false negatives.
- The `-c -o` support test appears twice in the visible range using the same cache variable. This is generated libtool redundancy, but changes to one copy without regenerating from M4 would be fragile.
- Platform-specific linker recipes are dense and shell-quoted. Small quoting changes can alter commands that are later double-evaluated by libtool or `config.status`.
- Several decisions are intentionally conservative for cross builds. `dlopen` self-tests return `cross`, endian detection falls back to object-file string scanning, and some runtime tests assume success or skip execution.
- The atomic builtin probes have two different semantics. Link tests detect whether the operation can be fully satisfied without unresolved helper calls on selected hosts; assembly tests infer the same by grepping for `__atomic_`. Compiler output changes, LTO-like behavior, or assembler naming differences could affect the result.
- `CFLAGS` is repeatedly replaced, not just appended, during probes. Most blocks restore it, but any early error or generated-code edit could leak temporary flags into later feature tests.
- Pthread detection is only performed when `config_path` contains `posix`. Targets that need pthreads but do not mark that path correctly may configure without the expected thread library flags.
- Symbol versioning depends on shared `libgcc_s`, linker flavor, target OS, and parsed linker version. The version parser is heuristic and special-cases gold, mold, and Wild as GNU-style-capable even when the numeric version path may not apply.
- The `--gc-sections` block is gated by `with_gnu_ld=notbroken`, while normal GNU ld detection sets `yes`; this suggests a deliberately disabled or historical test. Treat it as inactive unless earlier chunks show a nonstandard value assignment.
- CET support is limited to i386 and x86_64 Linux host triplets and requires compiler/assembler acceptance of `setssbsy`. Non-Linux CET-capable targets are disabled here.
- The generated `config.status` creation starts here and continues past line 17929. Any analysis of final file emission, depfile generation, libtool command execution, and `gstdint.h` generation requires later chunks.

## Unresolved Cross-Chunk References

- Earlier chunks define the initial Autoconf runtime, option parsing, canonical host/build/target variables, compiler discovery, dependency tracking, libtool setup before the PIC/static checks, and the saved `__libatomic_save_CFLAGS__`.
- The beginning of the libtool compiler and linker setup is before this range, including how `compiler`, `$GCC`, `$LD`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_simple_compile_test_code`, and platform defaults are selected.
- The source M4 macros behind this generated script are not visible here. Behavioral edits should normally be made in `configure.ac`, `acinclude.m4`, libtool macro inputs, or GCC configury macros, then regenerated.
- `${srcdir}/configure.tgt` is sourced in this chunk but not shown. It is required to explain `ARCH`, `config_path`, `tmake_file`, `try_ifunc`, `IFUNC_RESOLVER_ARGS`, `partial_libatomic`, and unsupported target decisions.
- Later chunks are needed for the rest of generated `config.status`, including completion of `CONFIG_HEADER` handling, command execution for `libtool` and `gstdint.h`, depfile handling, final output status, and cleanup.
- The final per-file merged research report for `sources/gcc/libatomic/configure` must combine this chunk with adjacent chunks to describe the full configure script lifecycle from startup through final `config.status` execution.
