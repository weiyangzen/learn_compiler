# Chunk Research: chunk_a3ccbf3ae3fc_0005

Source path: `sources/gcc/gcc/configure`
Line range: 35180-36902

## Scope

This chunk covers the final configure-time feature checks in `gcc/configure` and the generated machinery that writes and optionally runs `config.status`. It starts at the tail of the s390 excess floating-point precision probe, then handles x86 `-mfentry` defaulting, `perf` discovery and AArch64 AFDO profiler selection, linker hardening option detection, `-fhardened` availability, cache serialization, `LIBOBJS` normalization, an Automake conditional sanity check, and the emitted `config.status` script body.

Most of the chunk is generated Autoconf 2.69 shell code. The visible "APIs" are shell variables, generated `confdefs.h` macros, generated `config.status` options and tags, and configuration side effects such as output files, headers, links, dependency directories, and PO Makefiles.

## APIs And Configuration Outputs

- `ENABLE_S390_EXCESS_FLOAT_PRECISION` is defined in `confdefs.h` when the earlier s390 target-libc behavior probe concludes that `float_t` is clamped to double.
- `--enable-x86-64-mfentry` accepts `yes`, `no`, or `auto`. Invalid values call `as_fn_error`. In `auto`, GNU x86 targets matching `i?86-*-*gnu*` or `x86_64-*-*gnu*` default to `yes`; `ENABLE_X86_64_MFENTRY` is emitted as `1` or `0`.
- `PERF` is discovered with an Autoconf path search for `perf`, cache variable `ac_cv_path_PERF`, and user override support when `PERF` is already an absolute path.
- `AFDO_PROFILER` defaults to `perf`. On `cpu_type=aarch64`, the chunk probes `perf record -j any,u` and `perf list` to select plain `perf` when BRBE appears usable, or `perf_spe` when `arm_spe` is listed and BRBE is not available.
- `HAVE_LD_NOW_SUPPORT` and `HAVE_LD_RELRO_SUPPORT` are emitted according to `ld_is_gold`, in-tree GNU ld version checks, or `$gcc_cv_ld --help` text containing `-z now` or `-z relro`.
- `HAVE_FHARDENED_SUPPORT` is emitted as `1` for `target_os` values matching `linux*` or `gnu*`, otherwise `0`.
- `ac_config_files` is extended with `$all_outputs`, and `ac_config_commands` is extended with `default`; these become part of `config.status`'s default instantiation set.
- `config.status` exposes command-line APIs including `--help`, `--version`, `--config`, `--quiet`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, `--header=FILE[:TEMPLATE]`, and target tags such as `auto-host.h`, `depdir`, `gccdepdir`, `default-1`, `as`, `collect-ld`, `nm`, `dsymutil`, `clearcap.map`, `$all_outputs`, and `default`.
- The generated tag handlers can instantiate config files, config headers, config links, and config commands. Special command tags create dependency directories, build gettext PO files/Makefiles, chmod generated tool wrappers, create `cstamp-h`, and ensure common output directories exist.

## Control Flow

- Lines 35180-35203 close the s390 probe path: the cached probe result is printed, `CXXFLAGS` is restored, `enable_s390_excess_float_precision` is set from the probe or defaulted to `no`, and the macro is defined only for `yes`.
- Lines 35215-35242 parse and normalize `enable_x86_64_mfentry`, apply GNU x86 auto-defaulting, convert the boolean into `gif`, and append `ENABLE_X86_64_MFENTRY` to `confdefs.h`.
- Lines 35245-35307 perform `perf` lookup and AArch64-specific AFDO profiler detection. The AArch64 branch is conditional on both `PERF != no` and `cpu_type=aarch64`.
- Lines 35311-35375 perform independent feature checks for linker `-z now`, linker `-z relro`, and target support for `-fhardened`, appending one macro for each result.
- Lines 35377-35471 prepare output lists and serialize cache variables into `confcache`, filtering variables with embedded newlines, quoting cache assignments according to shell behavior, comparing against `$cache_file`, updating writable cache files atomically where possible, and removing the temporary cache file.
- Lines 35473-35500 finalize default `prefix`/`exec_prefix`, set `DEFS`, rewrite `LIBOBJS` and `LTLIBOBJS`, and verify that the `ENABLE_DARWIN_AT_RPATH` conditional has been defined.
- Lines 35502-35891 start writing `$CONFIG_STATUS`. The emitted script contains M4sh initialization, echo portability setup, path separator detection, helper functions, path helpers, symlink/copy capability detection, `mkdir -p` support, executable tests, and sed transforms for CPP and shell identifiers.
- Lines 35893-36159 append the `config.status` main body: log/version/usage text, configured file/header/link/command lists, option parsing, `--recheck` handling, config.log setup, init commands, target-to-action mapping, default action selection, and temporary-directory creation with cleanup traps.
- Lines 36160-36350 generate the AWK substitution machinery for `CONFIG_FILES`, including `@VAR@` substitution, `@file@` inclusion via `ac_subst_files`, carriage-return handling, and a VPATH cleanup sed script when `srcdir` is `.`.
- Lines 36352-36458 generate the AWK machinery for `CONFIG_HEADERS`, transforming `confdefs.h` into macro replacement tables and converting unmatched `#undef` entries into comments.
- Lines 36461-36867 emit the main `config.status` action loop. It parses tags by mode, finds input templates, creates output directories, computes build/source directory substitutions, then dispatches to file/header/link/command handlers and GCC-specific special commands.
- Lines 36870-36902 finish `config.status`, check write success, optionally execute it unless `no_create=yes`, restore config logging, propagate config.status failure, and finally warn about unrecognized configure options when option checking is enabled.

## State And Invariants

- `CXXFLAGS` must be restored after the s390 probe; the chunk preserves this with `CXXFLAGS="$saved_CXXFLAGS"` before leaving the target-specific block.
- The `enable_x86_64_mfentry` state has three accepted input values but is reduced to a numeric macro. Any value except final `yes` becomes `0`, including unresolved `auto` on non-GNU x86 targets.
- `PERF` is both an input override and an output variable assigned from `ac_cv_path_PERF`. `AFDO_PROFILER` is mutable state consumed later through substitutions outside this visible control block.
- Linker support booleans are conservative by default (`no`) and become `yes` only through recognized gold, in-tree GNU ld version, or explicit `$gcc_cv_ld --help` evidence.
- Cache writing intentionally drops variables containing newlines and treats `ac_cv_env_*` differently from other cache variables so environment cache entries can be overridden on reload.
- `LIBOBJS` and `LTLIBOBJS` are normalized from object names into `${LIBOBJDIR}`-prefixed object and libtool object lists using `$ac_objext` and `$U`.
- `CONFIG_STATUS` defaults to `./config.status`; it is temporarily added to `ac_clean_files` while being written, then `ac_clean_files` is restored.
- `config.status` relies on file descriptor `6` for user-visible output and file descriptor `5` for `config.log`. The parent configure script temporarily redirects FD 5 to `/dev/null` before invoking `config.status`.
- `config.status` uses `ac_need_defaults` to decide whether to instantiate all configured outputs or only explicitly requested tags/options.
- The generated temporary directory is created under the build tree with restrictive permissions and is normally removed by traps unless `--debug` is used.
- File generation is mostly atomic at the output-file level: config files write `$ac_tmp/out` then move it into place; config headers write `$ac_tmp/config.h` and compare before replacing.

## Dependencies

- Earlier chunks define or populate `target`, `target_os`, `cpu_type`, `CXXFLAGS`, `saved_CXXFLAGS`, `gcc_cv_float_t_clamped_to_double`, `ld_is_gold`, `in_tree_ld`, `gcc_cv_gld_major_version`, `gcc_cv_gld_minor_version`, `gcc_cv_ld`, `all_outputs`, `ac_subst_vars`, `ac_subst_files`, `confdefs.h`, `cache_file`, `LIBOBJS`, `ac_objext`, `ENABLE_DARWIN_AT_RPATH_TRUE/FALSE`, and many Autoconf helper variables.
- Runtime tools used by this chunk include the shell, `perf`, `grep`, `sed`, `sort`, `diff`, `mv`, `cat`, `chmod`, `expr`, `basename`, `dirname`, `ln`, `cp`, `mkdir`, `mktemp`, `tr`, `hostname` or `uname`, and `awk`.
- Generated `config.status` depends on templates and sources such as `config.in`, `exec-tool.in`, `$all_outputs` templates, `${srcdir}/config/$clearcap_map`, `$ac_aux_dir/mkinstalldirs`, PO directory files `POTFILES.in`, `LINGUAS`, `Makevars`, and `Rules-*`.
- Gettext PO Makefile generation depends on `ALL_LINGUAS`, `LINGUAS`, `OBSOLETE_ALL_LINGUAS`, `POTFILES.in`, and the convention that PO `Makefile.in` is generated from `Makefile.in.in`.
- Header generation depends on `confdefs.h` being complete before `config.status` is written, because the chunk embeds transformed macro definitions into `defines.awk`.
- The final invocation depends on `no_create` and `silent`, and on `$SHELL $CONFIG_STATUS` being executable enough to instantiate files in the current build directory.

## Risks

- Chunk-boundary risk: the line range starts inside the s390 floating-point precision configure logic. The compiler/link/run test that computes `gcc_cv_float_t_clamped_to_double` is outside this chunk.
- The AArch64 `perf` tests execute host commands during configure. `perf record -j any,u -o /dev/null /bin/true` can fail for permission, kernel, PMU, or container reasons unrelated to target capability, and the grep-based branch-stack error test is text-fragile.
- `test -x $PERF` is unquoted. A `PERF` override containing whitespace or shell metacharacters could break the test or command invocation; Autoconf path results normally avoid this.
- Linker option detection through `$gcc_cv_ld --help | grep` depends on help text spelling and may miss linkers that support an option without advertising it, or accept text from wrappers with different behavior.
- The in-tree GNU ld version checks rely on shell `test` operator precedence with mixed `-a` and `-o`, a common Autoconf idiom but easy to misread and fragile if version variables are unset or nonnumeric.
- `-fhardened` support is inferred only from `target_os` matching GNU/Linux, not from an actual compiler-driver option test in this chunk.
- Cache serialization intentionally mishandles or drops newline-containing values. That is documented locally but still means unusual cache values can disappear between configure runs.
- Much of `config.status` is generated shell/awk/sed code with heavy quoting and here-doc nesting. Small quoting edits can produce delayed failures when `config.status` runs rather than when `configure` writes it.
- The file/link handlers remove existing outputs before moving/linking replacements. Failures after removal can leave missing generated files.
- PO Makefile generation uses several unquoted variable expansions and sed substitutions derived from language lists and paths. It assumes conventional gettext file naming and trusted source-tree metadata.

## Unresolved Cross-Chunk References

- The beginning of the s390 excess floating-point precision check, including how `gcc_cv_float_t_clamped_to_double` is computed and cached, is before line 35180.
- The initial option parsing for `enable_s390_excess_float_precision`, `enable_x86_64_mfentry`, `no_create`, `silent`, `enable_option_checking`, and `ac_unrecognized_opts` is outside this chunk.
- The definitions and prior values of `all_outputs`, `CONFIG_HEADERS`, `CONFIG_LINKS`, `CONFIG_COMMANDS`, `ac_configure_args`, `ac_subst_vars`, `ac_subst_files`, `extrasub`, `clearcap_map`, `subdirs`, and `DEPDIR` are produced earlier by configure generation.
- The generated output templates and inputs referenced by `config.status` are outside this chunk, so the exact files created by `$all_outputs` and their substitutions require cross-file research.
- The consumers of emitted macros such as `ENABLE_X86_64_MFENTRY`, `ENABLE_S390_EXCESS_FLOAT_PRECISION`, `HAVE_LD_NOW_SUPPORT`, `HAVE_LD_RELRO_SUPPORT`, and `HAVE_FHARDENED_SUPPORT` are in generated headers and GCC source outside this shell slice.
- The subsequent behavior after line 36902 is outside this chunk; this slice ends immediately after the unrecognized-option warning block.
