# Chunk Research: chunk_73cad156a5dc_0002

Source path: `sources/gcc/zlib/configure`
Line range: 8987-14306

## Scope and Role

This chunk covers the late libtool/autoconf portion of zlib's generated `configure` script. It starts inside libtool's shared-library linker selection logic, continues through platform dynamic-linker and runtime-path characterization, probes `dlopen` and related self-loading behavior, decides shared/static library support, performs zlib-specific feature checks, computes installation directories and PIC mode, writes the configure cache, and generates then optionally executes `config.status`.

The end of the chunk also embeds the `config.status` program body and the generated `libtool` configuration command. It is not hand-written application logic; it is generated shell code whose main API surface is the set of shell variables, cache variables, generated files, and generated helper scripts consumed by `Makefile`, `config.status`, and `libtool`.

## Visible APIs and Entry Points

- Main configure-side observable outputs in this range are `confdefs.h` definitions, `confcache`, `Makefile` scheduling through `ac_config_files`, `config.status`, and the generated libtool script named by `ofile`.
- Libtool configuration variables populated here include `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `whole_archive_flag_spec`, `export_dynamic_flag_spec`, `allow_undefined_flag`, `no_undefined_flag`, `hardcode_libdir_flag_spec`, `hardcode_action`, `library_names_spec`, `soname_spec`, `shrext_cmds`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `shlibpath_var`, `version_type`, `need_lib_prefix`, `need_version`, `enable_dlopen`, `enable_dlopen_self`, and `enable_dlopen_self_static`.
- Autoconf-style probe helpers used here include `ac_fn_c_try_link`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, `ac_fn_c_check_func`, `ac_fn_c_check_header_compile`, and `ac_fn_c_check_header_mongrel`. These are defined before this chunk.
- The generated `config.status` defines shell helper APIs such as `as_fn_error`, `as_fn_set_status`, `as_fn_exit`, `as_fn_unset`, `as_fn_append`, `as_fn_arith`, `as_fn_mkdir_p`, and `as_fn_executable_p`.
- The generated libtool script receives injected helper functions, either XSI-shell variants or Bourne-compatible fallbacks, including `func_dirname`, `func_basename`, `func_dirname_and_basename` in the XSI path, `func_stripname`, `func_opt_split`, `func_lo2o`, `func_xform`, `func_arith`, `func_len`, and `func_append`.
- User-facing `config.status` options handled in the visible script include `--help`, `--version`, `--config`, `--quiet`/`--silent`, `--debug`, `--recheck`, and `--file=FILE[:TEMPLATE]`.
- Config targets recognized by the generated status script include `default-1`, `depfiles`, `libtool`, and `Makefile`.

## Core State

- Linker capability state is represented by `ld_shlibs`, `can_build_shared`, `enable_shared`, `enable_static`, `archive_cmds_need_lc`, and per-platform command variables. These decide whether libtool can build shared libraries and whether static libraries must remain enabled.
- Platform state flows through `host`, `host_os`, `host_cpu`, `host_vendor`, `GCC`, `with_gnu_ld`, `cc_basename`, `LD`, `CC`, `NM`, `STRIP`, `RANLIB`, `OBJDUMP`, `LDFLAGS`, `CPPFLAGS`, `CFLAGS`, and `LIBS`.
- Runtime-link state includes `dynamic_linker`, `runpath_var`, `shlibpath_var`, `shlibpath_overrides_runpath`, `hardcode_direct`, `hardcode_minus_L`, `hardcode_automatic`, `hardcode_into_libs`, `inherit_rpath`, and `variables_saved_for_relink`.
- Darwin-specific state includes `enable_darwin_at_rpath`, `_lt_install_name`, `_lt_dar_can_shared`, `_lt_dar_allow_undefined`, `_lt_dar_export_syms`, and tool variables such as `DSYMUTIL`, `NMEDIT`, `LIPO`, `OTOOL`, and `OTOOL64`.
- AIX state includes `aix_use_runtimelinking`, `aix_libpath`, `exp_sym_flag`, `no_entry_flag`, `shared_flag`, default import-library path extraction through `dump -H`, and special handling for old `collect2`.
- Dynamic loading state includes `lt_cv_dlopen`, `lt_cv_dlopen_libs`, `lt_cv_dlopen_self`, `lt_cv_dlopen_self_static`, `ac_cv_func_*`, and `ac_cv_lib_*` cache variables.
- zlib feature state includes `CPP`, `with_cross_host`, `gcc_no_link`, `ac_header_list`, `ac_cv_func_mmap_fixed_mapped`, `HAVE_MEMCPY`, `HAVE_STRERROR`, `HAVE_MMAP`, `HAVE_GETPAGESIZE`, and `HAVE_UNISTD_H`.
- Installation and multilib state includes `with_toolexeclibdir`, `with_cross_host`, `with_target_subdir`, `toolexecdir`, `toolexeclibdir`, `multiosdir`, `multilib_arg`, `PICFLAG`, `enable_host_shared`, and `enable_host_pie`.
- `config.status` generation state includes `CONFIG_STATUS`, `CONFIG_FILES`, `CONFIG_COMMANDS`, `ac_config_targets`, `ac_configure_args`, `ac_subst_vars`, `ac_config_files`, `ac_config_commands`, `ac_tmp`, `ac_file_inputs`, `ac_need_defaults`, `ac_write_fail`, and the large substitution tables written to awk scripts.

## Control Flow

- The chunk begins in the GNU-linker branch of libtool's shared-library setup. It completes platform cases for NetBSD, Solaris, SCO/SysV, SunOS, and default ELF-like systems, disabling shared library support when the linker cannot create a supported DSO.
- It then enters the non-GNU-linker platform matrix. Each `host_os` case assigns commands and flags for creating shared libraries, exporting symbols, hardcoding runtime library paths, and postinstall behavior. Major branches include AIX, AmigaOS, Windows-like targets, Darwin, FreeBSD, HP-UX, IRIX, NetBSD, OpenBSD, OS/2, OSF, Solaris, SunOS, SysV, UnixWare/SCO, and VxWorks.
- After platform selection, `ld_shlibs=no` clears runpath and archive-related command variables and forces `can_build_shared=no`. If shared libraries are potentially buildable, the script probes whether `-lc` must be explicitly included in shared-library link commands.
- Dynamic linker characterization starts by deriving `sys_lib_search_path_spec` from `CC -print-search-dirs` for GCC, normalizing path separators, considering the multilib OS directory, and de-duplicating paths through awk. It falls back to `/lib /usr/lib /usr/local/lib` for non-GCC compilers.
- The dynamic-linker `case $host_os` assigns library naming schemes, soname rules, shared suffixes, library path environment variables, postinstall commands, versioning style, default search paths, and whether hardcoded runtime paths override environment variables.
- The hardcode decision computes `hardcode_action` as `relink`, `immediate`, or `unsupported` based on available hardcode mechanisms and whether temporary build paths would be recorded. This can downgrade `enable_fast_install` to `no` or `needless`.
- If `enable_dlopen=yes`, the script discovers a load API by host and function/library probes. It prefers `load_add_on` on BeOS, `LoadLibrary` on MinGW-like systems, `dlopen` on Cygwin and most Unix-like systems, `dyld` fallback on Darwin, and checks `shl_load`, `-ldld`, `-ldl`, `-lsvld`, and `dld_link`.
- When `dlopen` is available, executable self-loading is tested by compiling and, when not cross-compiling, running a small program that calls `dlopen(0, ...)` and searches for `fnord` or `_fnord`. A second run repeats under the compiler's static-link flag.
- The script probes stripping support, reports final shared/static library decisions, applies AIX namespace rules that can disable static libraries when shared libraries are enabled, and restores the saved C compiler after libtool setup.
- It schedules `libtool` as an `ac_config_commands` target, sets Automake conditionals for Darwin `@rpath` and target-library mode, then locates and validates the C preprocessor with positive and negative preprocessing tests.
- For cross-host builds, the script assumes newlib and defines `HAVE_MEMCPY` and `HAVE_STRERROR`. Otherwise, it may run a substantial `mmap` correctness test, checks `getpagesize`, `memcpy`, `strerror`, and `unistd.h`, and writes matching `HAVE_*` macros.
- It parses `--with-toolexeclibdir`, computes target-specific library directories and optional multilib suffixes, chooses `PICFLAG` from `--enable-host-shared` or `--enable-host-pie`, and schedules `Makefile`.
- The cache-writing block serializes `_cv_` variables into `confcache`, strips values containing newlines when unsafe, atomically updates `$cache_file` when writable, and removes the temporary cache file.
- The `DEFS`, `LIBOBJS`, and `LTLIBOBJS` blocks transform `confdefs.h` macros and replacement object lists into Makefile-ready substitutions.
- `config.status` is generated as a standalone shell script. Its body reinitializes portable shell helpers, parses options and target tags, creates a private temporary directory, builds awk substitution machinery, instantiates configured files, runs command targets, and exits through `as_fn_exit`.
- `config.status` command target `default-1` sources `config-ml.in` when `Makefile` is generated. Target `depfiles` scans Automake-generated Makefiles for dependency include files and creates missing dummy files.
- The `libtool` command target writes a temporary libtool script, emits a large `# ### BEGIN LIBTOOL CONFIG` block from delayed-quoted configure variables, injects generated shell functions plus the tail of `ltmain.sh`, atomically installs it as `$ofile`, and marks it executable.
- At the end of `configure`, unless `--no-create` was used, the script closes `config.log` on fd 5, executes `$SHELL $CONFIG_STATUS` with optional `--quiet`, reopens `config.log`, and fails configure if `config.status` failed. It finally warns about unrecognized options when option checking is enabled.

## Dependencies

- This generated script depends on prior chunks for shell portability setup, command discovery, `as_*` variables, Autoconf helper functions, libtool defaults, option parsing, `ac_subst_vars`, and the initial values of most variables emitted into `config.status`.
- It depends on external tools commonly found during configure: shell, compiler/preprocessor/linker, `awk`, `sed`, `grep`, `sort`, `tr`, `diff`, `expr`, `basename`, `dirname`, `mkdir`, `mktemp`, `chmod`, `mv`, `cp`, `rm`, `ln`, `dump`, `strings`, `objdump`, `strip`, and platform linkers or import-library tools.
- It reads and executes project/build inputs including `confdefs.h`, `$cache_file`, `Makefile.in`, Automake dependency metadata in generated Makefiles, `${multi_basedir}/config-ml.in`, `$ac_aux_dir/ltmain.sh`, and any template named by `CONFIG_FILES`.
- It emits shell and awk fragments that depend on `ac_subst_vars`, `sed_quote_subst`, `double_quote_subst`, `delay_variable_subst`, and related quoting scripts being correct for delayed evaluation.
- The `mmap` test depends on system headers and functions such as `fcntl.h`, `sys/mman.h`, `malloc`, `rand`, `umask`, `creat`, `write`, `open`, `mmap`, `munmap`, `read`, and `close`; it can only be trusted when test executables can run.
- Platform branches assume detailed behavior of system linkers and dynamic loaders: AIX `LIBPATH` and import files, Darwin install names and `dyld`, Windows DLL import libraries, HP-UX `+h`/`+b`, Solaris mapfiles, IRIX registry options, ELF `RUNPATH`, and SysV/SCO `LD_RUN_PATH`.

## Risks and Invariants

- This range is generated code with dense quoting and delayed evaluation. Small manual edits can easily break nested here-documents, `$` expansion timing, sed escaping, or config.status/libtool regeneration.
- Many tests execute compiler or linker commands from user-supplied environment variables. Autoconf expects this, but it means configure behavior is highly sensitive to malformed `CC`, `LD`, `LDFLAGS`, `CPPFLAGS`, `LIBS`, `STRIP`, and PATH entries.
- The shared-library command matrix is platform-fragile. Incorrect `host_os`, `host_cpu`, `with_gnu_ld`, or `GCC` detection can silently choose invalid linker flags or disable shared libraries.
- The `archive_cmds_need_lc` probe evaluates constructed archive commands to search verbose linker output for `-lc`; command quoting or side effects in unusual compiler drivers can produce false positives or false negatives.
- Runtime-path decisions affect installed binary relocation and fast-install behavior. Misclassifying `hardcode_action`, `shlibpath_overrides_runpath`, or `inherit_rpath` can produce binaries that work in-tree but fail after installation, or force unnecessary relinking.
- Some probes are disabled or forced under cross-compilation or `GCC_NO_EXECUTABLES`. In those modes, `mmap`, `dlopen_self`, and related runtime results may be conservative defaults rather than measured behavior.
- The Linux `/etc/ld.so.conf` parser runs shell commands from awk for `include` directives. It is generated legacy configure logic and assumes local configuration files are trusted.
- The cache serialization intentionally drops variables containing newlines and has comments acknowledging imperfect newline handling. Reusing a corrupted or stale cache can override later configure runs.
- `config.status` writes files by removing the old target and moving a temporary output into place. Interrupted runs can leave partial temporary directories or missing generated files, though traps clean most normal interruption paths.
- The libtool generation block must append exactly the expected portions of `ltmain.sh`; missing or mismatched `ltmain.sh` will produce a truncated or invalid libtool script.
- The Automake dependency-file command uses sed/grep parsing of generated Makefiles. Nonstandard Makefile post-processing can prevent dummy dependency files from being created.

## Unresolved Cross-Chunk References

- The opening lines are inside a larger libtool shared-library selection case that begins before line 8987; earlier defaults for `tmp_sharedflag`, `tmp_addflag`, `supports_anon_versioning`, `ld_shlibs`, and many command variables are not visible here.
- Autoconf helper functions such as `ac_fn_c_try_link`, `ac_fn_c_try_cpp`, `ac_fn_c_try_run`, and header/function check wrappers are used but defined before this range.
- Initial option parsing for `--enable-*`, `--with-*`, `--host`, `--target`, `--cache-file`, `--silent`, `--no-create`, and related variables occurs before this chunk.
- The full `ac_subst_vars` list and many substitution values emitted into `config.status` are assembled in earlier chunks; this chunk only consumes them.
- The generated libtool script continues by copying code from `$ac_aux_dir/ltmain.sh`, which is outside this source file and controls the actual build-time libtool command behavior.
- The generated `Makefile` semantics are only visible through substitution and command scheduling here; the `Makefile.in` template and any generated `Makefile` rules are outside this chunk.
- Line 14306 ends just after the unrecognized-options warning. Any final cleanup, exit status handling, or trailing generated footer beyond this line must be resolved by the next chunk.
