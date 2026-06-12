# Chunk Research: chunk_7e4d190e6f87_0003

Source path: `sources/gcc/libgomp/configure`  
Line range: 17388-20189

## Scope

This chunk covers the end of libgomp's generated Autoconf `configure` script. It starts in the final OpenMP/Fortran ABI sizing checks, then performs configure finalization, writes `config.status`, and optionally executes that generated script. The chunk is primarily generated Autoconf, Automake, and Libtool shell code rather than hand-written runtime logic.

## APIs and Generated Interfaces

- `ac_fn_c_compute_int "$LINENO" EXPR VAR ""` is used for compile-time integer probes of OpenMP lock ABI properties, including `__alignof (omp_nest_lock_t)`, `sizeof (omp_lock_25_t)`, `__alignof (omp_lock_25_t)`, `sizeof (omp_nest_lock_25_t)`, and `__alignof (omp_nest_lock_25_t)`.
- `as_fn_error STATUS MESSAGE LINENO LOG_FD` is the central fatal-error API for unsupported ABI cases and generated-script failures.
- `as_fn_append VAR VALUE`, `as_fn_arith`, `as_fn_mkdir_p`, `as_fn_executable_p`, and `as_fn_unset` are emitted into `config.status` as portable shell helper APIs.
- `config.status` is generated as the main external interface from this range. It supports `--help`, `--version`, `--config`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, `--header=FILE[:TEMPLATE]`, `--quiet`, and explicit target tags.
- Generated `config.status` recognizes targets for `config.h`, `default-1`, `depfiles`, `libtool`, `omp.h`, `omp_lib.h`, `omp_lib.f90`, `libgomp_f.h`, `Makefile`, `testsuite/Makefile`, `libgomp.spec`, `testsuite/libgomp-test-support.pt.exp`, and `testsuite/libgomp-site-extra.exp`.
- The generated file-substitution path creates `subs.awk` from `ac_subst_vars` and applies sed plus awk substitution to `CONFIG_FILES`.
- The generated header-substitution path creates `defines.awk` from `confdefs.h` and applies it to `CONFIG_HEADERS`, including `config.h`.
- The `libtool` command writes a generated libtool script to `$ofile`, with the default C tag and an appended `FC` tag configuration.

## Control Flow

1. The chunk completes ABI probing for OpenMP lock types. `sizeof (omp_lock_25_t)` is mandatory and aborts on failure. The other visible alignment and nested-lock size probes do not have local `else` aborts in this chunk.
2. It computes Fortran kind values for OpenMP lock representations. Lock kinds default to their C struct sizes, but are forced to `8` when the lock is larger than 8 bytes or its alignment exceeds its size. This is explicitly a pointer-sized fallback for installed Fortran modules.
3. If the Fortran compiler is GNU, it validates `OMP_DEPEND_KIND`: kind 16 requires `OMP_INT128_SIZE == 16`; otherwise the kind must be 8. Failure aborts configure.
4. `CFLAGS` is restored from `save_CFLAGS`, then `get_gcc_base_ver` is selected as either `cat` or a sed command that strips a GCC version to its major number when `--with-gcc-major-version-only=yes`.
5. The script appends the final generated output files to `ac_config_files`.
6. It writes `confcache`, filters cache variables containing newlines, compares against `$cache_file`, and updates the cache atomically where possible.
7. Prefix defaults, `DEFS`, `LIBOBJS`, and `LTLIBOBJS` are finalized. Automake conditionals such as `GENINSRC`, `AMDEP`, plugin conditionals, versioned-shlib conditionals, and `USE_FORTRAN` are sanity-checked.
8. The configure script writes a new `$CONFIG_STATUS` shell script. This emitted script initializes portable shell behavior, parses `config.status` arguments, logs execution, installs captured configure state, prepares substitution scripts, processes requested files/headers/commands, and exits through `as_fn_exit`.
9. If `no_create != yes`, configure closes `config.log` fd 5 temporarily, invokes `$SHELL $CONFIG_STATUS` with `--quiet` when requested, reopens `config.log`, and exits nonzero if `config.status` failed.
10. At the end, unrecognized configure options produce a warning unless option checking is disabled.

## State and Data

- OpenMP ABI state: `OMP_LOCK_SIZE`, `OMP_LOCK_ALIGN`, `OMP_NEST_LOCK_SIZE`, `OMP_NEST_LOCK_ALIGN`, `OMP_LOCK_25_SIZE`, `OMP_LOCK_25_ALIGN`, `OMP_NEST_LOCK_25_SIZE`, `OMP_NEST_LOCK_25_ALIGN`, `OMP_LOCK_KIND`, `OMP_NEST_LOCK_KIND`, `OMP_LOCK_25_KIND`, `OMP_NEST_LOCK_25_KIND`, `OMP_DEPEND_KIND`, and `OMP_INT128_SIZE`.
- Build-option state: `with_gcc_major_version_only`, `get_gcc_base_ver`, `prefix`, `exec_prefix`, `DEFS`, `LIBOBJS`, `LTLIBOBJS`, `EXEEXT`, and Automake conditional variables.
- Generated-output state: `ac_config_files`, `ac_config_headers`, `ac_config_commands`, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`, `CONFIG_STATUS`, `ac_write_fail`, `as_write_fail`, and `ac_clean_files`.
- Cache state: `cache_file`, `confcache`, `ac_cv_*` variables, `ac_cv_env_*` variables, and shell variables filtered through `set`.
- `config.status` runtime state: `ac_need_defaults`, `ac_config_targets`, `ac_configure_extra_args`, `ac_cs_recheck`, `ac_cs_silent`, `debug`, `tmp`, `ac_tmp`, `ac_file`, `ac_mode`, `ac_tag`, `ac_file_inputs`, and computed source/build directory variables.
- Libtool state captured into generated script: `macro_version`, `macro_revision`, `enable_shared`, `enable_static`, `pic_mode`, `host`, `build`, tool variables such as `SED`, `GREP`, `LD`, `NM`, `AR`, and compiler/linker variables for both default C and `FC` tags.

## Dependencies

- Depends on earlier chunks for definitions and values of `ac_fn_c_compute_int`, `as_fn_error`, `as_echo`, `ac_subst_vars`, `confdefs.h`, `save_CFLAGS`, OpenMP lock type declarations, Fortran compiler detection, libtool probe variables, Automake conditional variables, and command-line option parsing.
- Uses POSIX shell utilities and portable fallbacks: `sed`, `awk`, `grep`, `expr`, `sort`, `diff`, `mv`, `rm`, `mkdir`, `mktemp`, `chmod`, `hostname`, `uname`, `tr`, `cat`, and shell builtins.
- Uses source/build templates and helper scripts: `*.in` templates for listed `CONFIG_FILES`, `config.h.in`, `${multi_basedir}/config-ml.in`, and `$ac_aux_dir/ltmain.sh`.
- Depends on Libtool substitution variables collected before this chunk, including default C compiler/linker settings and Fortran `FC` tag settings.
- The dependency-file command reads generated Makefiles and creates dummy dependency include files under each Makefile's `$(DEPDIR)`.

## Risks and Edge Cases

- Fortran OpenMP module ABI selection assumes 8-byte pointers even when the actual target pointer size differs, because installed Fortran modules are not multilibbed here. This can be risky for unusual targets.
- Several visible `ac_fn_c_compute_int` calls for alignments and nested-lock sizes do not abort locally on failure. Later use of unset or unexpected values would depend on earlier/default behavior outside this chunk.
- The cache writer intentionally drops variables containing newlines and warns for `_cv_` variables. This avoids malformed cache files but can hide complex cached values.
- Cache update is only atomic for some path shapes and writability cases. It avoids updating `/dev/null` and logs when the cache is unwritable.
- `config.status` creation relies heavily on here-documents, sed quoting, awk code generation, and delimiter collision avoidance. Incorrect values in substitution variables can still stress quoting paths.
- The substitution machinery has portability-specific branches for CR handling, broken `echo`, shell append support, `mkdir -p`, zsh, DJGPP, MSYS, AIX, HP-UX, UWIN, SunOS, and DOS config.log handling.
- `CONFIG_FILES` parsing may use `eval set x "$CONFIG_FILES"` when quoted targets are detected. This is generated Autoconf behavior but remains sensitive to quoting correctness.
- The dependency stub generator scans generated Makefiles with sed/grep and creates `# dummy` files. Unusual Automake formatting or paths with difficult characters could be missed.
- Libtool generation copies parts of `$ac_aux_dir/ltmain.sh`; if that file is missing or has unexpected markers, libtool creation fails.
- The final `config.status` execution is skipped when `no_create=yes`; in that mode this chunk creates `config.status` but not the configured output files.

## Unresolved Cross-Chunk References

- The definitions of OpenMP lock C types and the previous `sizeof (omp_lock_t)`, `sizeof (omp_nest_lock_t)`, `OMP_DEPEND_KIND`, and `OMP_INT128_SIZE` probes are outside this chunk.
- The full origin of `ac_subst_vars`, `confdefs.h`, and all substituted variables is outside this chunk.
- The complete set of `CONFIG_COMMANDS` is partially visible through target handling, but initial population of `config.h`, `default-1`, `depfiles`, and `libtool` commands occurs before this range.
- The values of Libtool variables used to emit default and `FC` tag configurations are established in earlier Libtool probe sections.
- The templates named in `ac_config_files` are not shown here, so the exact generated contents of `omp.h`, Fortran module headers, Makefiles, testsuite support files, and `libgomp.spec` require cross-chunk or cross-file review.
- Behavior after generated files exist, including actual compilation and installation semantics, is handled by generated Makefiles and libtool outside this source range.
