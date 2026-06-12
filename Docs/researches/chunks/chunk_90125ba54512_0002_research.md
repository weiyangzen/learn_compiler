# Chunk Research: chunk_90125ba54512_0002

Source: `sources/gcc/libgomp/configure`
Line range: 9138-17387

## Scope and Role

This chunk covers the middle-to-late body of the generated `libgomp` `configure` shell script. It starts inside libtool C compiler probing, performs most of the C and Fortran libtool tag configuration, then switches into libgomp-specific feature detection for headers, pthreads, offload plugins, allocation and timing APIs, futex/TLS support, visibility/export attributes, linker and symbol versioning features, testsuite helpers, target config inclusion, CET flags, cache writing, and the first OpenMP type-size computations.

The visible APIs are primarily Autoconf/libtool shell contracts: cached `*_cv_*` variables, generated `confdefs.h` preprocessor defines, Automake conditional variables ending in `_TRUE`/`_FALSE`, compiler/linker flag substitutions, and config-time fatal diagnostics through `as_fn_error`.

## APIs and Generated Outputs

- Libtool C compiler/linker state:
  - Tests `lt_cv_prog_compiler_pic_works`, `lt_cv_prog_compiler_static_works`, and `lt_cv_prog_compiler_c_o`.
  - Mutates `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_can_build_shared`, and `need_locks`.
  - Populates linker command templates such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `old_archive_from_new_cmds`, `whole_archive_flag_spec`, `export_symbols_cmds`, and hardcoding-related variables.
  - Computes dynamic-linker metadata: `dynamic_linker`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `hardcode_action`, `variables_saved_for_relink`, and `enable_fast_install`.

- Libtool dynamic loading outputs:
  - Probes `dlopen`, `shl_load`, `dld_link`, and library variants `-ldl`, `-ldld`, `-lsvld`.
  - Sets `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `lt_cv_dlopen`, and `lt_cv_dlopen_libs`.

- Library build-mode outputs:
  - Decides `can_build_shared`, `enable_shared`, `enable_static`, `striplib`, and `old_striplib`.
  - Adds `ac_config_commands="$ac_config_commands libtool"`.
  - Sets host DLL flags in `lt_host_flags` and Darwin conditional `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`.

- Maintainer and Fortran support:
  - Parses `--enable-maintainer-mode`, sets `USE_MAINTAINER_MODE`, `MAINTAINER_MODE_TRUE/FALSE`, and `MAINT`.
  - Creates/touches `libgfortran.spec` and appends `-L.` to `FCFLAGS`.
  - Selects `FC` from `$GFORTRAN`, `${ac_tool_prefix}gfortran`, or `gfortran`; determines `ac_cv_fc_compiler_gnu`, `GFC`, and `ac_cv_prog_fc_g`.
  - Runs a full libtool Fortran tag setup when `FC` is usable, populating `_FC` variants of linker, PIC, archive, dependency, hardcode, and shared-library variables.
  - Appends `-Wall -L../libgfortran` and later CET flags to `FCFLAGS`.
  - Sets `USE_FORTRAN_TRUE/FALSE` from `ac_cv_fc_compiler_gnu`.

- Header and function defines:
  - Defines `STDC_HEADERS`, `TIME_WITH_SYS_TIME`, `STRING_WITH_STRINGS`.
  - Checks and may define `HAVE_PTHREAD_H`, `HAVE_UNISTD_H`, `HAVE_SEMAPHORE_H`, `HAVE_SYS_LOADAVG_H`, `HAVE_SYS_SYSCTL_H`, and `HAVE_SYS_TIME_H`.
  - Iterates externally prepared `$ac_header_list` and `$ac_func_list`, producing `HAVE_*` defines for each detected header/function.
  - Checks common libgomp functions and allocation APIs: `getloadavg`, `clock_gettime`, `strtoull`, `aligned_alloc`, `posix_memalign`, `memalign`, and `_aligned_malloc`.
  - May define `HAVE_CLOCK_GETTIME` after adding `-lrt`.
  - Compile-probes and may define `HAVE_UNAME`, `HAVE_GETHOSTNAME`, and `HAVE_GETPID`.

- Threading, runtime, and target-feature defines:
  - Determines pthread linkage using `-pthread` first, then `-lpthread`; sets `XPCFLAGS=" -Wc,-pthread"` for the libtool compile path when appropriate.
  - Defines `LIBGOMP_USE_PTHREADS` unless `libgomp_use_pthreads=no`; defines `LIBGOMP_OFFLOADED_ONLY` for accelerator-only targets; defines `OFFLOAD_DEFAULTED` when requested upstream.
  - Computes and defines `SIZEOF_VOID_P`.
  - Checks plugin support with `dlsym` in `-ldl`, sets `DL_LIBS`, and defines `PLUGIN_SUPPORT` or errors if offloading was requested without plugin support.
  - Parses `--enable-offload-targets`, determines `PLUGIN_NVPTX`, `PLUGIN_GCN`, `offload_plugins`, `offload_targets`, `offload_additional_options`, and `offload_additional_lib_paths`, and defines `OFFLOAD_PLUGINS`.
  - Sets Automake conditionals `PLUGIN_NVPTX_TRUE/FALSE` and `PLUGIN_GCN_TRUE/FALSE`.
  - Handles Darwin broken POSIX semaphores with `HAVE_BROKEN_POSIX_SEMAPHORES`.
  - Handles RTEMS `_Mutex_Control` detection with `HAVE_STRUCT__MUTEX_CONTROL`.
  - Parses `--enable-linux-futex`, validates Linux/uClinux `SYS_gettid` and `SYS_futex`, and warns when NPTL support is uncertain.
  - Checks pthread affinity APIs and may define `HAVE_PTHREAD_AFFINITY_NP`.
  - Parses `--enable-tls`, detects real `__thread` support, and may define `HAVE_TLS`; separately detects emutls codegen and may define `USE_EMUTLS`.
  - Checks and may define `HAVE_ATTRIBUTE_VISIBILITY`, `HAVE_ATTRIBUTE_DLLEXPORT`, `HAVE_ATTRIBUTE_ALIAS`, `HAVE_SYNC_BUILTINS`, `HAVE_AS_SYMVER_DIRECTIVE`, `HAVE_SYMVER_SYMBOL_RENAMING_RUNTIME_SUPPORT`, and `LIBGOMP_GNU_SYMBOL_VERSIONING`.

- Linker and symbol versioning outputs:
  - Resolves `LD` from `gcc -print-prog-name=ld`, `$PATH`, or user override.
  - Sets `with_gnu_ld`, `lt_cv_prog_gnu_ld`, `libgomp_ld_is_gold`, `libgomp_ld_is_mold`, `libgomp_ld_is_wild`, `libgomp_gnu_ld_version`, `OPT_LDFLAGS`, and sometimes `SECTION_LDFLAGS`.
  - Parses `--enable-symvers` and normalizes it to `no`, `gnu`, or `sun`.
  - Checks shared `libgcc_s` availability, including suffix discovery through a `-shared -shared-libgcc` verbose compile.
  - Sets conditionals `LIBGOMP_BUILD_VERSIONED_SHLIB_TRUE/FALSE`, `LIBGOMP_BUILD_VERSIONED_SHLIB_GNU_TRUE/FALSE`, and `LIBGOMP_BUILD_VERSIONED_SHLIB_SUN_TRUE/FALSE`.

- Testsuite/build helper outputs:
  - Determines `CPU_COUNT` through `getconf`, `nproc`, OS-specific tools, and fallback sources.
  - Finds `FLOCK` from `flock` or, if `perl` is available, falls back to `${srcdir}/testsuite/flock`.
  - Sources `${srcdir}/configure.tgt`, then applies target-provided `XCFLAGS`, `config_path`, and `tmake_file`.
  - Builds `tmake_file` as Makefile-ready `$(srcdir)/config/...` entries for existing config fragments.
  - Writes/updates `confcache`.
  - Sets `multilib_arg` and `link_gomp`.
  - Begins OpenMP ABI integer computations: `INTPTR_T_KIND`, `OMP_INT128_SIZE`, `OMP_DEPEND_KIND`, `OMP_LOCK_SIZE`, `OMP_LOCK_ALIGN`, and starts `OMP_NEST_LOCK_SIZE`.

## Control Flow

The chunk is linear shell generated from Autoconf macros, but it contains several large decision trees.

1. C libtool compiler validation continues from a previous chunk. The script compiles or links `conftest` programs to validate PIC, static, and `-c -o` support. Failed PIC disables shared builds; failed static support clears `lt_prog_compiler_static`; failed `-c -o` may force hard-link locking or warn that parallel make is unsafe.

2. Libtool linker support branches first on whether GNU ld interface should be used. Large `case $host_os` blocks then assign per-platform shared-library command templates, symbol export mechanisms, runtime path behavior, and dynamic linker metadata. The branch covers Windows-like, Darwin, AIX, Linux/GNU/uClinux, Solaris, BSDs, HP-UX, IRIX, QNX, OS/2, VxWorks, and other hosts.

3. Dynamic loading support is detected only if `enable_dlopen=yes`. The script picks native loader APIs by OS, probes fallback libraries, then for `dlopen` tries runtime self-dlopen tests unless cross-compiling. Results are collapsed into user-facing `enable_dlopen_self` and `enable_dlopen_self_static`.

4. C libtool setup closes by reporting shared/static library choices and restoring C compilation variables.

5. Maintainer mode and host DLL install flags are set, then Fortran discovery begins. If `FC` is unavailable or `no`, the Fortran libtool tag is skipped. Otherwise, the chunk repeats much of the libtool setup for the Fortran tag using `_FC` variables, including compiler dependency parsing, PIC/static flag detection, shared-linker command generation, dynamic linker properties, libc-link decision, and hardcode action.

6. After restoring C mode, libgomp-specific checks run. Header tests precede pthread linkage tests. Accelerator-only targets skip pthread requirements, while most hosts must link a pthread test or configure aborts.

7. Offload plugin parsing is driven by `enable_offload_targets`. Each comma-separated target may include an install directory after `=`, maps currently to `nvptx` or `gcn`, and is accepted only for supported host/target pointer-size combinations.

8. Linux futex detection is gated by target OS and `--enable-linux-futex`. Default mode first verifies syscall compile/link availability, then probes NPTL-related pthread symbols or warns if runtime pthread support is uncertain. Explicit `yes` turns missing syscall definitions into a fatal error.

9. TLS detection has different paths for cross and native builds. Cross builds use compile/link tests. Native builds run test programs, including a pthread test that verifies `__thread` storage differs by thread. If native static-link testing unexpectedly reaches a cross-running branch, it errors through Autoconf's standard cross-compile diagnostic.

10. Linker feature detection resolves `LD`, classifies GNU/non-GNU and gold/mold/wild variants, derives a numeric version, chooses optimization flags, normalizes symbol versioning mode, and verifies `.symver` assembler support.

11. The chunk ends after target-specific setup and cache writing. It starts the OpenMP lock ABI size computation by temporarily adding the discovered `omp-lock.h` include path to `CFLAGS`; the final `OMP_NEST_LOCK_SIZE` result and subsequent config substitutions are outside this chunk.

## State and Side Effects

- Mutates process-wide shell variables heavily: `CFLAGS`, `FCFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CC`, `FC`, `GCC`, `LD`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_symvers`, `enable_tls`, `enable_cet`, `XCFLAGS`, and many libtool variables. Most temporary compiler/linker flag changes are saved and restored locally, but some changes are intentionally retained, including `LIBS="-lpthread $LIBS"` when `-lpthread` is required, `LIBS="-lrt $LIBS"` when `clock_gettime` needs librt, `DL_LIBS=-ldl`, and appended `FCFLAGS`.
- Writes numerous temporary files and directories: `conftest.*`, `conftest` directories, `out/`, `conftest.err`, `conftest.er2`, `conftest.exp`, `conftest.s`, `conftest.so`, and `libgfortran.spec`.
- Appends preprocessor definitions to `confdefs.h`.
- Writes `confcache`, compares it with `$cache_file`, and updates `$cache_file` atomically for path-like cache names when writable.
- Sources `. ${srcdir}/configure.tgt`, importing target-specific shell state such as `XCFLAGS`, `config_path`, `tmake_file`, and possibly `libgomp_use_pthreads` or other target switches.
- Reads host system files and commands for detection: `/etc/ld.so.conf`, `/proc/cpuinfo`, Windows registry paths under `/proc/registry`, `dmesg`, `system_profiler`, `sysctl`, `psrinfo`, `kstat`, `lscpu`, `getconf`, `nproc`, `getconf GNU_LIBPTHREAD_VERSION`, compiler output, linker `--version`, `objdump`, and `dump` on AIX.

## Dependencies

- Autoconf helper functions defined earlier in the file: `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_compute_int`, `ac_fn_fc_try_compile`, `ac_fn_fc_try_link`, `ac_fn_c_check_func`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_type`, and `as_fn_error`.
- Tool variables and commands established earlier: `$CC`, `$GFORTRAN`, `$FC`, `$LD`, `$NM`, `$AR`, `$RANLIB`, `$STRIP`, `$OBJDUMP`, `$SED`, `$GREP`, `$EGREP`, `$AWK`, `$ECHO`, `$RM`, `$SHELL`, `$CPP`, `$CPPFLAGS`, `$CFLAGS`, `$FCFLAGS`, `$LDFLAGS`, `$LIBS`, `$host`, `$host_os`, `$host_cpu`, `$host_vendor`, `$target`, `$target_os`, `$srcdir`, `$toolexeclibdir`, `$bindir`, `$libexecdir`, `$target_alias`, `$gcc_version`, `$cache_file`, `$ac_objext`, `$ac_exeext`, and many libtool values seeded before line 9138.
- Runtime/system dependencies for feature tests include pthread headers/libraries, dynamic loader libraries, librt, GNU or native ld, assembler support for `.symver` and CET instructions, and platform-specific CPU-count commands.
- Target configuration depends on `${srcdir}/configure.tgt` and files under `${srcdir}/config/`, including `omp-lock.h` and target makefile fragments.

## Risks and Edge Cases

- Generated libtool platform tables are brittle by design. A small edit in one host branch can break shared library naming, rpath behavior, import library generation, or relinking only on that OS.
- Many tests execute compiler/linker commands via `eval` and interpolate previously computed command templates. Quoting changes can alter behavior for compiler paths or flags containing spaces.
- Feature detection uses cache variables aggressively. Stale `config.cache` values can bypass tests and produce inconsistent `confdefs.h`, libtool settings, or ABI constants.
- Several probes run test executables. Cross-compilation paths often degrade to compile/link-only results, but some native-only branches call `as_fn_error` if they unexpectedly need to run while cross-compiling.
- The pthread detection permanently prepends `-lpthread` to `LIBS` if `-pthread` is insufficient. Later `link_gomp` includes `$LIBS`, so an early detection result affects installed specs and final linkage.
- Plugin support is fatal when offload targets are requested but `dlsym` in `-ldl` is unavailable. This couples offload configuration to host dynamic-loading support.
- Offload target parsing silently skips unsupported plugin/host pointer-size combinations after setting plugin flags to `0`; users may request a target that does not result in a configured plugin unless other diagnostics exist outside this chunk.
- TLS native detection depends on running a pthreaded executable and assumes the address of a `__thread` variable differs across threads. Broken runtime TLS may be caught, but cross builds cannot run the equivalent test.
- CET auto-detection is limited to Linux x86/x86_64 hosts and requires both target multi-byte NOP support and assembler support for `setssbsy`. Explicit `--enable-cet=yes` makes missing assembler support fatal.
- The `with_gnu_ld = "notbroken"` branch for `--gc-sections` appears intentionally disabled or unreachable in normal `yes/no` flows; `OPT_LDFLAGS=-Wl,-O1` is the active GNU ld optimization path.
- CPU-count detection executes many host commands and parses localized or platform-specific output. It falls back to `1`, which is safe but may underutilize testsuite parallelism.
- The chunk starts an ABI-sensitive OpenMP lock-size computation at the very end. Failure to find or include the right `omp-lock.h` can make `OMP_LOCK_SIZE` fatal or produce incorrect ABI constants.

## Unresolved Cross-Chunk References

- The chunk begins mid-libtool setup. Initial definitions for C libtool variables such as `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `lt_prog_compiler_wl`, `compiler`, `lt_simple_compile_test_code`, `lt_simple_link_test_code`, `ac_compile`, `ac_link`, `need_locks`, `can_build_shared`, `enable_shared`, `enable_static`, and `save_CFLAGS` are from earlier lines.
- The large C libtool branch depends on prior linker discovery and platform variables. Earlier chunks likely set `with_gnu_ld`, `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `host_alias`, `cc_basename`, and common libtool support functions.
- `$ac_header_list`, `$ac_func_list`, `enable_offload_targets`, `enable_offload_defaulted`, `libgomp_use_pthreads`, `libgomp_offloaded_only`, `multilib`, and `config_path` are referenced but not fully initialized in this chunk.
- The sourced `${srcdir}/configure.tgt` is not visible here. It can alter `XCFLAGS`, `tmake_file`, `config_path`, target pthread behavior, and other target-specific state that subsequent checks consume.
- The line range stops immediately after beginning the `OMP_NEST_LOCK_SIZE` computation. Its result handling, additional OpenMP ABI constants, generated substitution validation, `config.status` creation, and Makefile/libtool output emission are in later chunks.
- The final meaning of many Automake conditionals and substitutions is outside this chunk; this chunk only sets shell variables that later `config.status` or generated Makefile fragments consume.
