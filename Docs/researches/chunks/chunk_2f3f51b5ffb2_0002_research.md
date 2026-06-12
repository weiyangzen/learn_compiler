# Chunk Research: chunk_2f3f51b5ffb2_0002

Source path: `sources/gcc/libphobos/configure`  
Line range: 9204-17275

## Scope and Role

This chunk is generated Autoconf/Libtool shell code for `libphobos`. It starts inside the C Libtool compiler probe sequence, completes C shared-library/dynamic-linker setup, repeats much of the Libtool tag setup for the D compiler (`GDC`) with `_D`-suffixed variables, then runs libphobos/libdruntime-specific target, dependency, and feature detection. The chunk ends while writing the generated `config.status` script and serializing Libtool variables into it.

The code is not an application API surface in the usual sense. Its "APIs" are configure-time shell variables, cache variables, command-line options, generated config files, and Autoconf helper functions used by later Makefile generation and Libtool.

## Configure-Time Inputs and APIs

- Command-line options handled or consumed in this chunk include `--enable-werror`, `--with-gcc-major-version-only`, `--with-libatomic`, `--with-libbacktrace`, `--with-target-system-zlib`, `--with-cross-host`, `--enable-version-specific-runtime-libs`, `--with-toolexeclibdir`, `--enable-libphobos`, `--with-libphobos-druntime-only`, and `--enable-libphobos-checking`.
- Compiler/linker command APIs are exercised through Autoconf helpers such as `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_try_cpp`, `ac_fn_c_check_func`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_member`, and `ac_fn_d_try_compile`/`ac_fn_d_try_link`.
- The chunk appends generated outputs to `ac_config_files`: `Makefile`, `libdruntime/gcc/config.d`, `libdruntime/gcc/libbacktrace.d`, `src/libgphobos.spec`, `testsuite/testsuite_flags`, `libdruntime/Makefile`, `src/Makefile`, and `testsuite/Makefile`.
- It appends the `libtool` config command to `ac_config_commands`, then later writes `CONFIG_STATUS` with option parsing for `--recheck`, `--file`, `--header`, `--config`, `--version`, `--debug`, and silent mode.
- It sources `${srcdir}/configure.tgt`, so host support decisions for `LIBPHOBOS_SUPPORTED` and `LIBDRUNTIME_ONLY` are delegated outside this chunk.

## Libtool C Probe Flow

- The chunk begins by finishing the C compiler `-fno-rtti -fno-exceptions` probe and conditionally appending those flags to `lt_prog_compiler_no_builtin_flag`.
- It computes C compiler PIC/linker/static flags in `lt_prog_compiler_pic`, `lt_prog_compiler_wl`, and `lt_prog_compiler_static` using `GCC`, `host_os`, `host_cpu`, `cc_basename`, and platform-specific cases. Unsupported or unusual targets can clear `enable_shared` or `lt_prog_compiler_can_build_shared`.
- It validates the PIC flag by compiling a test object and checking warnings against the captured compiler boilerplate. Failure clears `lt_prog_compiler_pic` and disables shared-library build capability for that compiler.
- It validates static-link flags through a link test, validates `-c -o` support, and uses hard-link checks to determine whether `need_locks` can be disabled when the compiler lacks direct `-c -o` support.
- It constructs shared-library linker behavior: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `allow_undefined_flag`, `no_undefined_flag`, export-symbol commands, hardcode/rpath behavior, `whole_archive_flag_spec`, `link_all_deplibs`, and `archive_cmds_need_lc`. This logic is mostly a large `host_os`/GNU-ld case table.
- It determines whether `-lc` must be explicitly linked by compiling a test object, evaluating `archive_cmds`, and grepping verbose linker output for ` -lc `.

## Dynamic Linker and Runtime Loading Flow

- The dynamic-linker block derives system library search paths from `$CC -print-search-dirs`, `-print-multi-os-directory`, `/etc/ld.so.conf`, and platform defaults.
- It sets platform metadata such as `version_type`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `shlibpath_overrides_runpath`, `hardcode_into_libs`, `need_lib_prefix`, `need_version`, `finish_cmds`, and dynamic linker names.
- Linux-like targets probe whether `LD_LIBRARY_PATH` overrides runpath by linking a test executable with an rpath and inspecting it with `OBJDUMP -p`.
- `hardcode_action` is derived as `relink`, `immediate`, or `unsupported` from hardcode/runpath capability. It can force `enable_fast_install=no` or `enable_fast_install=needless`.
- If `enable_dlopen` is enabled, the chunk locates a runtime loader API (`load_add_on`, `LoadLibrary`, `dlopen`, `dyld`, `shl_load`, or `dld_link`) and needed libraries (`-ldl`, `-ldld`, `-lsvld`). For `dlopen`, it can compile and run programs to test whether executables can `dlopen(0)` themselves, and whether statically linked executables can do the same. Cross builds record `cross` and later map that to unknown.
- Library stripping is configured through GNU `strip` detection or Darwin-specific `strip -x`/`strip -S`.
- Shared/static build decisions are finalized by combining `can_build_shared`, `enable_shared`, `enable_static`, and AIX namespace constraints.

## D Libtool Tag Flow

- The chunk switches to D test sources, saves `GDCFLAGS`, sets `GDCFLAGS` with `-fno-druntime -nostdinc -I $phobos_cv_abs_srcdir/libdruntime`, and defines simple D compile/link snippets.
- It temporarily maps Libtool's compiler variables to `GDC`: `CC=${GDC-"gdc"}`, `CFLAGS=$GDCFLAGS`, `GCC=yes`, `compiler_D=$CC`, and `LD_D=$CC`. Original C compiler state is saved in `lt_save_CC`, `lt_save_CFLAGS`, and `lt_save_GCC`.
- The D tag repeats PIC/static/`-c -o`/locking/linker-shared-library detection with `_D` variables: `lt_prog_compiler_pic_D`, `lt_prog_compiler_wl_D`, `lt_prog_compiler_static_D`, `archive_cmds_D`, `archive_expsym_cmds_D`, `hardcode_*_D`, `archive_cmds_need_lc_D`, and `hardcode_action_D`.
- Unlike the C dynamic-linker section, this D tag reuses shared dynamic-linker state such as `shlibpath_overrides_runpath` rather than recomputing a full separate dynamic-linker table in this chunk.
- After D Libtool setup, C compiler variables and `GDCFLAGS` are restored.
- Phobos then overrides Libtool's D PIC semantics: when shared libraries are enabled, `phobos_lt_pic_flag=-prefer-pic`, `phobos_compiler_pic_flag=$lt_prog_compiler_pic_D`, and `phobos_compiler_shared_flag=-fversion=Shared`; then `lt_prog_compiler_pic_D` is rewritten to include both PIC and D shared-runtime conditional compilation flags, and `pic_mode` is reset to `default`.

## Libphobos and Libdruntime Feature Flow

- The code canonicalizes `libphobos_builddir` and `libphobos_srcdir`, prepares `multilib_arg`, handles `--enable-werror`, and sets `WERROR_FLAG=-Werror` when requested.
- It probes whether `GDC` accepts `-ffunction-sections -fdata-sections` under `-g -Werror`, setting `SECTION_FLAGS` on success.
- Target CPU is normalized into automake conditionals for `aarch64`, `arm`, `loongarch`, `mips`, `powerpc`, `x86`, `s390x`/`DRUNTIME_CPU_SYSTEMZ`, and `s390`.
- Target OS is parsed from `target_os` into `druntime_cv_target_os`, then mapped to automake conditionals for AIX, Android, Darwin, DragonFlyBSD, FreeBSD, NetBSD, OpenBSD, Linux, MinGW, Solaris, and a broader POSIX conditional.
- `$GDC -v` is parsed for `Thread model:` and mapped to `DCFG_THREAD_MODEL` values `Posix`, `Single`, or `Win32`; unknown models are fatal.
- C probes set runtime configuration booleans for ARM EABI unwinder, minfo section bracketing (`DCFG_MINFO_BRACKETING`), `struct dl_phdr_info.dlpi_tls_modid`, Solaris/x86 TLS transition linker workarounds (`OS_LINK_SPEC`), Linux `getrandom` syscall availability (`OS_DFLAGS=-fversion=linux_legacy_emulate_getrandom` on absence), and `qsort_r`.
- D link probes search for libraries providing `malloc`, `pthread_create`, `cosf`, and `clock_gettime`, adding `-lc`, `-lpthread`, `-lm`, or `-lrt` to `LIBS` when required.
- D atomic builtin probes test byte, short, int, and long `gcc.builtins.__atomic_*` operations. Byte/short/int success enables `DCFG_HAVE_ATOMIC_BUILTINS`; long success enables `DCFG_HAVE_64BIT_ATOMICS`.
- `libatomic` integration is controlled by `enable_libatomic` and `with_libatomic`; when enabled it sets `DCFG_HAVE_LIBATOMIC=true` and `LIBATOMIC=../../libatomic/libatomic_convenience.la`, otherwise it reports disabled.
- `libbacktrace` integration is controlled by `enable_libbacktrace` and `with_libbacktrace`; when enabled it sets `LIBBACKTRACE=../../libbacktrace/libbacktrace.la`, temporarily adds `-I../libbacktrace`, checks `backtrace-supported.h`, and preprocesses `BACKTRACE_SUPPORTED`, `BACKTRACE_USES_MALLOC`, and `BACKTRACE_SUPPORTS_THREADS`.
- Network and context dependencies are added to `LIBS`: it reuses `lt_cv_dlopen_libs` when Libtool found dlopen libraries, tries `connect` in libc then `-lsocket`, handles a combined `-lsocket -lnsl` fallback for `accept`, and tries `gethostbyname` in `-lnsl`.
- Fiber context switching avoids `swapcontext` on CPUs with external asm support (`aarch64`, `arm`, x86, `powerpc`). Other targets must find `swapcontext` in libc or `-lucontext`, or configure exits.
- zlib handling validates `--with-target-system-zlib=yes|no|auto`, probes compile and run of `gzopen` with `-lz`, and either adds `-lz`, errors if required but unavailable, or uses `../../zlib/libz_convenience.la`.
- GCC D version paths come from `$srcdir/../gcc/BASE-VER`, optionally reduced to the major version by `--with-gcc-major-version-only`.
- Installation directory logic derives `libphobos_toolexecdir`, `libphobos_toolexeclibdir`, and `gdc_include_dir` from version-specific runtime settings, cross-host settings, `--with-toolexeclibdir`, `host_alias`, `target_alias`, `gcc_version`, and `$GDC -print-multi-os-directory`.
- Libphobos support is decided by sourced target metadata plus a Solaris/x86 linker TLS workaround guard, then `use_libphobos` and `only_libdruntime` set automake conditionals `ENABLE_LIBPHOBOS_*` and `ENABLE_LIBDRUNTIME_ONLY_*`.
- Libphobos checking flags parse comma-separated `--enable-libphobos-checking` values into `CHECKING_DFLAGS`, including release/assert/valgrind-related D flags.
- If minfo bracketing is unavailable, `DRTSTUFF_SPEC` points to `$srcdir/src/drtstuff.spec`; otherwise it uses `/dev/null`. `SPEC_PHOBOS_DEPS` captures `LIBS`, `libtool_VERSION` is set to `7:0:0`, default `GDCFLAGS` becomes `-g -O2` if unset, and `WARN_DFLAGS` combines `-Wall` with `WERROR_FLAG`.
- Header sanity checks require `stdio.h`, define `HAVE_stddef_h`/`HAVE_stdlib_h` when present, and detect Valgrind headers/macros. Requested Valgrind checking is fatal if no usable Valgrind header is found.

## State Mutated in This Chunk

- Global build mode: `enable_shared`, `enable_static`, `enable_fast_install`, `can_build_shared`, `pic_mode`, `need_locks`.
- C Libtool state: `lt_prog_compiler_*`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `hardcode_*`, `runpath_var`, `shlibpath_var`, `dynamic_linker`, `library_names_spec`, `soname_spec`, `striplib`, `old_striplib`, `variables_saved_for_relink`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`.
- D Libtool state: `_D` variants of compiler, archive, hardcode, export, and link command variables, plus Phobos-specific PIC/shared flags.
- Feature booleans/config values: `DCFG_THREAD_MODEL`, `DCFG_ARM_EABI_UNWINDER`, `DCFG_MINFO_BRACKETING`, `DCFG_DLPI_TLS_MODID`, `DCFG_HAVE_QSORT_R`, `DCFG_HAVE_ATOMIC_BUILTINS`, `DCFG_HAVE_64BIT_ATOMICS`, `DCFG_HAVE_LIBATOMIC`, `BACKTRACE_*`, `OS_DFLAGS`, `OS_LINK_SPEC`, `LIBATOMIC`, `LIBBACKTRACE`, `LIBZ`, `LIBS`.
- Automake conditionals: `ENABLE_DARWIN_AT_RPATH_*`, `DRUNTIME_CPU_*`, `DRUNTIME_OS_*`, `ENABLE_LIBPHOBOS_*`, `ENABLE_LIBDRUNTIME_ONLY_*`, `am__EXEEXT_*`.
- Output lists and files: `ac_config_files`, `ac_config_commands`, `confcache`, `$cache_file`, `LIBOBJS`, `LTLIBOBJS`, and the generated `$CONFIG_STATUS` script.

## Dependencies

- Relies on prior chunk setup for Autoconf helper functions, `confdefs.h`, compiler variables (`CC`, `GDC`, `CPP`, `CFLAGS`, `GDCFLAGS`, `LDFLAGS`, `LIBS`), host/build/target triplet variables, Libtool helper variables (`macro_version`, `macro_revision`, `objdir`, `global_symbol_pipe`, etc.), and initial option defaults such as `enable_shared`, `enable_static`, `enable_dlopen`, `enable_libatomic`, and `enable_libbacktrace`.
- Uses external tools: shell, `sed`, `awk`, `grep`/`egrep`, `diff`, `sort`, `uniq`, `mkdir`, `chmod`, `rm`, `mv`, `ln`, `objdump`, `strip`, `nm`, `ar`, `ranlib`, `ld`, compiler drivers, and optionally `ldconfig`.
- Reads target/system files or generated project files: `/etc/ld.so.conf`, `$srcdir/../gcc/BASE-VER`, `${srcdir}/configure.tgt`, `../libbacktrace/backtrace-supported.h`, zlib headers/libraries, Valgrind headers, and system C headers such as `<link.h>`, `<unwind.h>`, and `<sys/syscall.h>`.
- Depends on Autoconf cache variables (`lt_cv_*`, `ac_cv_*`, `druntime_cv_*`) to avoid re-running probes and writes cache results back through `confcache`.

## Risks and Fragile Points

- This is generated shell with extensive platform case tables. Hand edits are risky because ordering and variable namespace conventions are assumed by later Libtool/config.status generation.
- Several probes execute compiler- or linker-generated test programs. Cross compilation maps some results to conservative values, but zlib deliberately treats cross-run inability as not found, which can force bundled zlib unless explicitly required.
- Many feature tests rely on warnings being filtered against boilerplate; compilers that emit unusual warnings can incorrectly disable PIC/static flags or compiler support.
- The D Libtool pass temporarily replaces `CC`, `CFLAGS`, and `GCC`; incomplete restoration would corrupt later C tests. This chunk restores them before libphobos-specific C probes.
- `LIBS` is cumulatively mutated by library searches; ordering matters for platforms where `-lsocket`, `-lnsl`, `-lrt`, `-lm`, `-lpthread`, or `-ldl` must appear after dependent objects.
- Host/target confusion is possible: Libtool cases generally key off `host_os`, while libdruntime feature conditionals often key off `target_cpu`, `target_os`, or `target`. Changes need to preserve the intended build/host/target distinction.
- `configure.tgt` is sourced and can set critical support variables. Failures or unexpected values there directly alter whether libphobos builds.
- The cache writer drops variables containing newlines and rewrites cache files with shell quoting assumptions that are portable but not robust for unusual values.
- The generated `config.status` bootstrap is only partially visible in this chunk; serialized variables continue past the line range, so truncation-aware review is needed before reasoning about all substitutions.

## Unresolved Cross-Chunk References

- The chunk starts mid-probe. The setup of `lt_cv_prog_compiler_rtti_exceptions`, initial Libtool variables, Autoconf helper functions, compiler discovery, option defaults, and `confdefs.h` definitions are in earlier lines.
- `phobos_cv_abs_srcdir` is used in D include paths but is defined before this chunk.
- `enable_libatomic`, `enable_libbacktrace`, `enable_dlopen`, `enable_darwin_at_rpath`, `multilib`, `multi_basedir`, `with_multisubdir`, and related top-level GCC build variables are expected from earlier configure logic.
- The full `config.status` body, substitution tables, `config.status` command handlers, generated Makefile adjustments, and final exit behavior continue after line 17275.
- The semantics of generated output templates (`Makefile.in`, `libdruntime/gcc/config.d.in`, `src/libgphobos.spec.in`, testsuite templates) are outside this chunk, so this report can identify variables prepared for substitution but not all consuming template behavior.
