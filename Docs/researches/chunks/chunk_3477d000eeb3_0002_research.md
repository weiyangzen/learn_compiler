# Chunk Research: chunk_3477d000eeb3_0002

Source path: `sources/gcc/libobjc/configure`  
Line range: 9041-14540

## Scope

This chunk covers the middle-to-end portion of the generated `configure` script for GCC's Objective-C runtime. It is dominated by Libtool host probing, dynamic linker characterization, optional `dlopen` support tests, stripping/shared/static library decisions, libobjc-specific feature checks, Boehm GC option handling, cache/config output generation, and the generated `config.status` body that creates `Makefile`, `config.h`, and `libtool`.

## APIs And Outputs

The chunk does not define public C APIs. Its effective shell-script API is the Autoconf/Libtool configuration surface and generated outputs:

- User-facing options consumed here include `--enable-darwin-at-rpath`, `--enable-dlopen`, `--enable-tls`, `--enable-objc-gc`, `--with-target-bdw-gc`, `--with-target-bdw-gc-include`, `--with-target-bdw-gc-lib`, and `--with-gcc-major-version-only`.
- Configuration files/commands registered or emitted include `Makefile`, `config.h`, and the `libtool` config command through `ac_config_files`, `ac_config_headers`, and `ac_config_commands`.
- Preprocessor defines appended to `confdefs.h` include `STDC_HEADERS`, `HAVE_SCHED_H`, `HAVE_TLS`, and `HAVE_BITFIELD_TYPE_MATTERS` when their tests succeed.
- Substitution variables set for generated Makefiles include `SET_MAKE`, `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`, `extra_ldflags_libobjc`, `OBJC_GCFLAGS`, `OBJC_BOEHM_GC`, `OBJC_BOEHM_GC_INCLUDES`, `OBJC_BOEHM_GC_LIBS`, and `get_gcc_base_ver`.
- The generated `config.status` exposes standard options such as `--help`, `--version`, `--config`, `--recheck`, `--file`, `--header`, `--quiet`, and `--debug`.
- The generated `libtool` file receives a large serialized configuration block, including compiler/linker tools, archive command templates, hardcode behavior, search paths, library naming rules, `dlopen` support state, and strip commands.

The chunk calls existing Autoconf helper functions rather than defining them initially: `as_fn_error`, `as_fn_append`, `ac_fn_c_try_link`, `ac_fn_c_try_compile`, `ac_fn_c_try_run`, `ac_fn_c_check_func`, and `ac_fn_c_check_header_mongrel`. It later writes a fresh `config.status` script that defines its own local helpers such as `as_fn_error`, `as_fn_exit`, `as_fn_unset`, `as_fn_append`, `as_fn_arith`, `as_fn_mkdir_p`, and `as_fn_executable_p`.

## Control Flow

The opening section continues Libtool's shared-library linker decision tree. It finishes GNU-ld handling for several systems, then handles non-GNU linker cases keyed by `host_os` and often `host_cpu`, `host_vendor`, `GCC`, and `with_gnu_ld`. These branches populate variables such as `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `allow_undefined_flag`, `no_undefined_flag`, `hardcode_libdir_flag_spec`, `whole_archive_flag_spec`, `export_symbols_cmds`, `link_all_deplibs`, and `ld_shlibs`. If shared linking is not supported, `can_build_shared` is disabled.

The script then determines whether `-lc` must be explicitly added to shared-library link commands. It only probes this when shared libraries are enabled, GCC is in use, and the archive command is a simple `$CC ...` command. The probe compiles a trivial object, runs the candidate archive command with verbose flags, greps for ` -lc `, and caches the result in `lt_cv_archive_cmds_need_lc`.

Next, the dynamic linker characteristics block computes default system library search paths. With GCC it parses `$CC -print-search-dirs`, normalizes separators, applies `-print-multi-os-directory`, canonicalizes paths through an `awk` script, and assigns `sys_lib_search_path_spec`; otherwise it falls back to `/lib /usr/lib /usr/local/lib`. A large `host_os` case sets library naming/versioning rules, runtime path environment variables, dynamic linker names, default dlsearch paths, `finish_cmds`, and `hardcode_into_libs`. Linux-like targets additionally test whether `LD_LIBRARY_PATH` overrides `DT_RUNPATH` by linking a test program with a fake hardcoded libdir and inspecting it with `$OBJDUMP`.

Hardcoding behavior is summarized into `hardcode_action`. If the platform hardcodes paths in ways that require relinking, or if inherited rpaths are enabled, `enable_fast_install` is disabled. If runtime library path variables override runpaths, or shared libraries are disabled, fast install is marked unnecessary.

When `enable_dlopen=yes`, the script probes possible dynamic-loading mechanisms. It selects platform defaults for BeOS, Windows-like hosts, Cygwin, and Darwin, otherwise checks for `shl_load`, `shl_load` in `-ldld`, `dlopen`, `dlopen` in `-ldl`, `dlopen` in `-lsvld`, and `dld_link` in `-ldld`. If `dlopen` is selected, it optionally compiles and runs test programs that call `dlopen(0, ...)` and `dlsym` for `fnord` and `_fnord`, both for normal and statically linked programs. Cross compilation records `cross` and later maps non-yes/no results to `unknown`.

The library stripping block chooses `striplib` and `old_striplib`: GNU `strip` uses `--strip-unneeded` and `--strip-debug`, Darwin uses `-x` and `-S` if `STRIP` exists, and other hosts report no stripping support.

The script reports final shared/static build decisions. AIX-specific branches may disable static libraries when shared libraries use the same archive namespace. It restores the C compiler state after Libtool setup, registers the `libtool` config command, and checks whether `make` propagates `$(MAKE)`.

Libobjc-specific control follows. Darwin host flags are adjusted after Libtool initialization: old Darwin uses `-Wl,-single_module`; newer Darwin uses `$(lt_host_flags)` and, when `--enable-darwin-at-rpath` is active, adds `-Wc,-nodefaultrpaths` and `-Wl,-rpath,@loader_path`. The script requires `stdio.h`, checks ANSI C headers, checks `sched.h`, tests target TLS support, tests whether bitfield declared type affects layout, and handles optional Boehm GC support.

Boehm GC handling starts with `--enable-objc-gc`, defaulting to `no`. If enabled or auto-enabled, it builds include/library flags from default `-lgc` or from multilib-aware `--with-target-bdw-gc*` paths. It requires include and lib paths to be paired, resolves entries against `${CC-gcc} --print-multi-directory`, prefers `libgc.la` when present, otherwise uses `-L... -lgc`, and validates system GC by linking and, when not cross-compiling, running a `GC_init()` test. `auto` degrades to no-GC with a warning if not found; explicit `yes` errors out.

The final output phase writes `confcache`, updates `$cache_file` if writable and changed, normalizes `prefix` and `exec_prefix`, expands `LIBOBJS`/`LTLIBOBJS`, verifies Automake conditionals, writes the `config.status` script, and optionally executes it unless `no_create=yes`. `config.status` then builds substitution AWK scripts, generates configured files and headers, executes multilib setup for `Makefile`, and emits a complete executable `libtool` script by combining serialized configuration with `ltmain.sh`.

## State

Important mutable state carried through this chunk includes:

- Linker capability state: `ld_shlibs`, `can_build_shared`, `enable_shared`, `enable_static`, `enable_fast_install`, `archive_cmds_need_lc`, `hardcode_action`.
- Platform/linker command templates: `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `old_archive_cmds`, `old_archive_from_new_cmds`, `old_archive_from_expsyms_cmds`, `export_symbols_cmds`, `whole_archive_flag_spec`, `export_dynamic_flag_spec`.
- Runtime/link naming state: `dynamic_linker`, `version_type`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `shlibpath_var`, `runpath_var`, `shlibpath_overrides_runpath`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`.
- Hardcoding state: `hardcode_libdir_flag_spec`, `hardcode_libdir_flag_spec_ld`, `hardcode_libdir_separator`, `hardcode_direct`, `hardcode_direct_absolute`, `hardcode_minus_L`, `hardcode_shlibpath_var`, `hardcode_automatic`, `hardcode_into_libs`, `inherit_rpath`.
- Feature-test cache variables: `lt_cv_archive_cmds_need_lc`, `lt_cv_shlibpath_overrides_runpath`, `lt_cv_dlopen`, `lt_cv_dlopen_self`, `lt_cv_dlopen_self_static`, `lt_cv_prog_compiler__b`, `gcc_cv_have_tls`, `gt_cv_bitfield_type_matters`, `ac_cv_header_stdc`, `ac_cv_header_sched_h`, and several `ac_cv_lib_*` values.
- Temporary compile/link state: repeated save/restore of `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `libdir`, and `allow_undefined_flag`.
- GC state: `enable_objc_gc`, `with_target_bdw_gc`, `with_target_bdw_gc_include`, `with_target_bdw_gc_lib`, `BDW_GC_CFLAGS`, `BDW_GC_LIBS`, `use_bdw_gc`, `system_bdw_gc_found`, and derived Objective-C GC substitution variables.
- Output-generation state: `ac_config_files`, `ac_config_headers`, `ac_config_commands`, `CONFIG_STATUS`, `ac_subst_vars`, `confdefs.h`, `confcache`, `LIBOBJS`, `LTLIBOBJS`, `ac_clean_files`, `ac_write_fail`, and the generated script's local `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`, `tmp`, and AWK substitution maps.

## Dependencies

This chunk depends heavily on variables and helper definitions established earlier in `configure`, including compiler identity and command variables (`CC`, `GCC`, `LD`, `NM`, `AR`, `RANLIB`, `STRIP`, `OBJDUMP`, `CPP`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`), host/build triplet decomposition (`host`, `host_os`, `host_cpu`, `host_vendor`, `build`, `target`), Libtool variables (`lt_prog_compiler_wl`, `lt_prog_compiler_pic`, `lt_prog_compiler_static`, `_lt_dar_allow_undefined`, `_lt_dar_export_syms`, `_lt_dsymutil`, `lt_cv_ld_force_load`, `lt_save_CC`, `macro_version`, `macro_revision`, `ofile`, `ltmain`-related paths), Autoconf helpers, and shell portability variables (`as_echo`, `SED`, `GREP`, `EGREP`, `AWK`, `RM`, `LN_S`, `PATH_SEPARATOR`, `as_nl`).

External tool dependencies include compiler/linker execution, `awk`, `sed`, `grep`, `diff`, `sort`, `tr`, `dump` on AIX, `strings` for old AIX collect2 checks, `objdump` for Linux RUNPATH checks, `mktemp` or `mkdir` for temporary directories, `chmod`, `mv`, `cp`, `hostname`/`uname`, and platform-specific dynamic loader/linker utilities. Header/library probes depend on target headers and libraries such as `stdio.h`, standard ANSI C headers, `sched.h`, `pthread.h`, `dlfcn.h`, and `gc/gc.h`.

Generated output depends on input templates and support scripts outside this chunk: `Makefile.in`, `config.h.in`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh`.

## Risks

- This is generated Autoconf/Libtool shell code; small quoting, delimiter, or substitution changes can break portability across old Bourne shells, zsh, ksh, Windows-like shells, or platforms with unusual path syntax.
- Many probes are compile/link/run tests. Cross compilation, `gcc_no_link=yes`, missing target headers, missing libraries, or non-runnable test binaries can change results or raise fatal errors.
- The `eval`-based command templates intentionally double-expand variables. Incorrectly escaped user paths, linker flags, or command substitutions can corrupt generated `libtool` or produce unsafe shell behavior.
- Host cases encode legacy platform behavior. Changing one branch can alter shared-library naming, rpath, undefined-symbol policy, or static/shared build decisions for a specific OS/CPU/compiler combination.
- Linux `RUNPATH` detection uses a fake `/foo` libdir and `$OBJDUMP -p`; a missing or incompatible objdump may misclassify `shlibpath_overrides_runpath`.
- Boehm GC option handling is strict for explicit paths and explicit `--enable-objc-gc=yes`; missing multilib mapping or mismatched include/lib options are fatal.
- TLS probing uses static linking and pthread tests where possible. Targets that support basic `__thread` but fail static or threaded runtime checks may have TLS disabled.
- `config.status` creation writes executable scripts and configured outputs, so failures in filesystem permissions, temporary directory creation, or input-template lookup abort configuration late.

## Unresolved Cross-Chunk References

- The beginning of the shared-library linker case is before line 9041; earlier chunks define initial defaults, GNU-ld setup, and variables that this chunk continues to mutate.
- Autoconf helper functions used for compile/link/run/header/function tests are defined earlier in the file, while this chunk only calls them before writing a separate `config.status`.
- Values such as `_lt_dar_allow_undefined`, `_lt_dar_export_syms`, `_lt_dsymutil`, `lt_cv_ld_force_load`, `lt_host_flags`, `lt_simple_link_test_code`, `lt_simple_compile_test_code`, `lt_save_CC`, `ac_subst_vars`, and `extrasub` are established outside this range.
- `MAINTAINER_MODE_TRUE/FALSE` is validated here but defined elsewhere.
- The generated `libtool` body depends on `$ac_aux_dir/ltmain.sh`; only the insertion and configuration wrapper are visible here, not the full runtime implementation.
- The generated `config.status` continues by executing or finishing after this chunk's range only insofar as the final invocation and unrecognized-option warning are shown; behavior of generated `Makefile`, `config.h`, and `libtool` is determined by templates and scripts outside this chunk.
