# Chunk Research: chunk_34793997dec8_0007

Source: `sources/gcc/libstdc++-v3/configure`
Line range: 57809-59364

## Scope

This chunk is the final generated `configure` tail for `libstdc++-v3`. It finishes writing the generated `$CONFIG_STATUS` script, embeds the file/header substitution machinery, emits the `config.status` per-target action loop, embeds the `libtool` generation command body, handles libstdc++-specific postprocessing for generated Makefiles and scripts, then optionally executes `$CONFIG_STATUS`.

The chunk starts midstream: the `CONFIG_FILES` substitution table has already been built in prior lines as `conf$$subs.sh` and `conf$$subs.awk`, and this section chooses a safe delimiter and converts that data into AWK code embedded in `$CONFIG_STATUS`.

## APIs and Generated Interfaces

### Generated `config.status` file substitution API

Lines 57825-57908 append code to `$CONFIG_STATUS` that creates `$ac_tmp/subs1.awk` and normalizes it into `$ac_tmp/subs.awk`. The generated AWK interface is:

- `S[key]`: substitution value table populated from `conf$$subs.awk`.
- `S_is_set[key]`: membership table for configured substitutions.
- Input lines are split on `@`, and `@KEY@` spans are replaced when `S_is_set[KEY]` is true.
- `FS` is set to the control-G character, effectively avoiding accidental field splitting during normal line processing.

The implementation deliberately chunks long values at 148 characters and escapes quotes/backslashes before embedding them into the generated AWK script. This is an Autoconf portability pattern for old sed/awk/shell limits.

### Generated `config.status` header substitution API

Lines 57933-58042 append the `CONFIG_HEADERS` setup. If `$CONFIG_HEADERS` is non-empty, `config.status` creates `$ac_tmp/defines.awk`. The generated AWK interface is:

- `D[macro]`: configured macro replacement value parsed from `confdefs.h`.
- `P[macro]`: optional function-like macro parameter list.
- `D_is_set[macro]`: membership table for macros that should be defined.
- Header template lines matching `#define NAME`, `#define NAME(...)`, or `#undef NAME` are rewritten from `D/P`.
- Unresolved `#undef` directives become comments, which prevents predefined platform macros such as `_POSIX_SOURCE` from being undefined by generated headers.

The macro name regex is built from `as_cr_Letters` and `as_cr_alnum`, which must have been initialized in earlier Autoconf runtime setup.

### Generated `config.status` tag loop

Lines 58045-58329 emit the central `config.status` loop:

- Modes are encoded as `:F` for config files, `:H` for config headers, and `:C` for config commands.
- Tags are built from `$CONFIG_FILES`, `$CONFIG_HEADERS`, and `$CONFIG_COMMANDS`.
- For `:F` and `:H`, input templates are resolved first from the build tree, then from `$srcdir` if relative.
- Per-output directory variables are recomputed for each generated output: `ac_dir`, `ac_dir_suffix`, `ac_top_builddir_sub`, `ac_top_build_prefix`, `ac_srcdir`, `ac_top_srcdir`, `ac_abs_srcdir`, and related absolute build/source paths.

This loop is a generated dispatch API for all configured files, headers, and commands that earlier chunks registered into `CONFIG_*`.

### Generated config file instantiation

Lines 58173-58263 implement the `:F` path for config files:

- Prefixes relative `INSTALL` and `MKDIR_P` with `ac_top_build_prefix` where needed.
- Handles the historical `datarootdir` compatibility hack by detecting old templates that reference `@datadir@`, `@docdir@`, `@infodir@`, `@localedir@`, or `@mandir@` without declaring `datarootdir`.
- Constructs `ac_sed_extra`, combining `ac_vpsub`, `extrasub`, standard directory substitutions, install-tool substitutions, and optional dataroot substitutions.
- Runs `eval sed "$ac_sed_extra" "$ac_file_inputs" | $AWK -f "$ac_tmp/subs.awk"` and writes the result to `$ac_tmp/out`.
- Moves `$ac_tmp/out` into `$ac_file`, or prints it when output is `-`.

### Generated config header instantiation

Lines 58264-58321 implement the `:H` path:

- Prepends a generated comment containing `configure_input`.
- Runs `$AWK -f "$ac_tmp/defines.awk"` over header templates.
- Avoids rewriting the destination file if `diff` reports no change.
- Writes an Automake-style `stamp-hN` file based on the header's position in `$config_headers`.

### Generated config command dispatch

Lines 58323-59329 implement `:C` command logging and the concrete command cases visible in this chunk:

- `default-1`: if `Makefile` was regenerated, sources `${multi_basedir}/config-ml.in` with `ac_file=Makefile` to add multilib support.
- `libtool`: writes the generated libtool script to `${ofile}T`, then installs it as `$ofile`.
- `generate-headers`: runs `(cd include && ${MAKE-make} pch_build=)`.

### Generated libtool script content

Lines 58338-59147 are the `libtool` config command. It writes a shell script whose public behavior is inherited from `ltmain.sh`, with configuration variables embedded by this `configure` run.

The generated libtool script exposes or configures:

- General libtool settings: `available_tags`, `macro_version`, shared/static build booleans, `pic_mode`, `fast_install`, `SHELL`, `ECHO`, host/build triples, `SED`, grep tools, `NM`, `LN_S`, object/executable suffixes, archive tools, lock settings, symbol conversion pipelines, `objdir`, Mach-O helper tools, library naming specs, install hooks, hardcoding behavior, search paths, dlopen behavior, strip commands, linker/compiler command fragments, dependency lists, export symbol settings, and `file_list_spec`.
- AIX-specific environment behavior for `aix3*`, setting and exporting `COLLECT_NAMES` if unset.
- Utility shell functions inserted before the bulk of `ltmain.sh`: `func_dirname`, `func_basename`, `func_dirname_and_basename` only for XSI shells, `func_stripname`, `func_opt_split`, `func_lo2o`, `func_xform`, `func_arith`, `func_len`, and `func_append`.
- A `CXX` tag configuration appended after the base script, defining C++-specific linker, compiler, archive, module, hardcode, export, prelink, and dependency settings.

The code selects faster parameter-expansion implementations when `$xsi_shell` is `yes`; otherwise it emits Bourne-compatible sed/expr implementations.

## Control Flow

1. Lines 57809-57823 choose a delimiter not present in the substitution data, source `conf$$subs.sh`, validate the delimiter count against `ac_delim_num`, and clean up `conf$$subs.sh`.
2. Lines 57825-57908 embed the generated substitution AWK code into `$CONFIG_STATUS` and normalize carriage returns for platforms where sed supports the configured CR expression.
3. Lines 57910-57931 optionally define `ac_vpsub` when building in-place (`srcdir=.`) so generated Makefiles do not retain problematic `VPATH = $(srcdir)` style entries.
4. Lines 57933-58042 embed header-generation machinery if `$CONFIG_HEADERS` is non-empty.
5. Lines 58045-58188 begin the emitted `config.status` dispatcher: parse mode tags, resolve input files, compute per-output source/build directory variables, and initialize config-file-specific install variables.
6. Lines 58190-58263 instantiate `CONFIG_FILES`.
7. Lines 58264-58321 instantiate `CONFIG_HEADERS` and write `stamp-hN`.
8. Lines 58323-59329 execute registered `CONFIG_COMMANDS`, including libtool generation and libstdc++ Makefile postprocessing.
9. Lines 59332-59337 close the generated `$CONFIG_STATUS` script, restore `ac_clean_files`, and fail if any earlier append to `$CONFIG_STATUS` set `ac_write_fail`.
10. Lines 59348-59359 optionally run `$SHELL $CONFIG_STATUS`, temporarily redirecting file descriptor 5 away from `config.log` to avoid DOS append issues.
11. Lines 59360-59363 warn about unrecognized configure options when option checking is enabled.

## State and Data Mutations

Persistent/generated files and directories:

- `$CONFIG_STATUS`: appended throughout this chunk; becomes an executable shell script that performs final generation.
- `$ac_tmp/subs1.awk`, `$ac_tmp/subs.awk`: generated by `config.status` for `@VAR@` substitution.
- `$ac_tmp/defines.awk`: generated by `config.status` for config header substitution when headers are requested.
- `$ac_tmp/stdin`, `$ac_tmp/out`, `$ac_tmp/config.h`: temporary files used during output creation.
- Generated output files named by `$CONFIG_FILES` and `$CONFIG_HEADERS`.
- `stamp-hN` files adjacent to generated headers.
- `$ofile` and `${ofile}T`: the generated libtool script and its temporary file.
- `vpsed$$` and `tmp$$`: per-Makefile temporary files used by libstdc++ postprocessing.

Important shell state:

- `ac_delim` is mutated until it is unique against substitution/header input data.
- `ac_vpsub` is conditionally set only for in-place builds.
- `ac_mode`, `ac_tag`, `ac_file`, `ac_file_inputs`, and `configure_input` drive the generated dispatcher.
- `ac_top_build_prefix`, `ac_top_builddir_sub`, `ac_srcdir`, `ac_top_srcdir`, `ac_abs_srcdir`, and related path variables are recomputed per output.
- `ac_datarootdir_hack` and `ac_datarootdir_seen` control compatibility substitutions and warnings.
- `ml_norecursion` is set to `yes` before sourcing `config-ml.in` for many Makefiles, then cleared and unset.
- `ac_cs_success` captures the result of running `config.status` without letting the `if` block's shell status accidentally mask failure.

## Dependencies

This chunk depends heavily on Autoconf and Libtool state established before line 57809:

- `conf$$subs.sh`, `conf$$subs.awk`, and `ac_delim_num` from earlier substitution-table construction.
- `CONFIG_STATUS`, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`, `config_headers`, `ac_tmp`, `ac_pwd`, `srcdir`, `INSTALL`, `MKDIR_P`, `AWK`, `SHELL`, `as_fn_error`, `as_fn_exit`, `as_fn_append`, `as_fn_mkdir_p`, `as_dirname`, `as_expr`, `as_echo`, `as_cr_Letters`, `as_cr_alnum`, `ac_cr`, `ac_cs_awk_cr`, `extrasub`, and `ac_write_fail`.
- Tooling commands: `sed`, `grep`, `diff`, `expr`, `mv`, `rm`, `cp`, `chmod`, `hostname`, `uname`, and `make` via `${MAKE-make}`.
- Libtool configuration variables from earlier detection: `macro_version`, `macro_revision`, `enable_shared`, `enable_static`, `pic_mode`, `enable_fast_install`, `lt_*` variables, compiler/linker fragments, path specs, and CXX tag variables.
- External files sourced/read by generated commands: `${multi_basedir}/config-ml.in` and `$ac_aux_dir/ltmain.sh`.
- Generated input templates corresponding to entries in `CONFIG_FILES` and `CONFIG_HEADERS`.

The code also assumes shell portability conventions from earlier Autoconf setup, including `$RM`, `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, `$xsi_shell`, and `$lt_shell_append`.

## Libstdc++-Specific Postprocessing

Lines 59148-59326 contain target-specific actions after generic file generation:

- `scripts/testsuite_flags` and `scripts/extract_symvers` are marked executable.
- Many generated Makefiles are postprocessed with a temporary `vpsed$$` sed script that removes a source-directory prefix expression from generated content, then appends `MULTISUBDIR =`.
- The Makefiles receiving this treatment are:
  - `include/Makefile`
  - `libsupc++/Makefile`
  - `src/Makefile`
  - `src/c++98/Makefile`
  - `src/c++11/Makefile`
  - `src/c++17/Makefile`
  - `src/c++20/Makefile`
  - `src/c++23/Makefile`
  - `src/c++26/Makefile`
  - `src/filesystem/Makefile`
  - `src/libbacktrace/Makefile`
  - `src/experimental/Makefile`
  - `doc/Makefile`
  - `po/Makefile`
  - `testsuite/Makefile`
  - `python/Makefile`
- For each of those Makefiles, `${multi_basedir}/config-ml.in` is sourced with `ml_norecursion=yes`, which lets multilib metadata be appended without recursively configuring subdirectories.
- `generate-headers` triggers precompiled header/header generation in `include` using `${MAKE-make}` with `pch_build=`.

## Risks and Edge Cases

- Delimiter exhaustion: lines 57810-57821 and 57951-57960 retry only a bounded number of delimiter variants. If generated substitution data or `confdefs.h` contains all attempted delimiters, configuration fails.
- Quoting fragility: this chunk embeds sed, awk, and shell fragments into here-documents that are themselves appended to a generated shell script. Incorrect escaping in an upstream variable can corrupt `$CONFIG_STATUS`, generated AWK, or generated libtool.
- `eval sed "$ac_sed_extra"` at lines 58245-58246 intentionally evaluates a generated sed program. This is standard Autoconf behavior but sensitive to unescaped values in `extrasub`, directory variables, and template inputs.
- Input path resolution rejects absolute template fallbacks for missing absolute paths and cannot handle DOS-style paths containing `:` in `$ac_f`, as noted in comments around lines 58074-58082.
- Header generation compares `diff "$ac_file" "$ac_tmp/config.h"` without first checking that `$ac_file` exists. Missing files are tolerated because `diff` exits non-zero, but unusual `diff` behavior could affect portability.
- Temporary file names `vpsed$$` and `tmp$$` are predictable within the build directory. In normal configure execution this is acceptable, but concurrent config.status invocations in the same directory could collide.
- The Makefile postprocessing pattern removes the literal generated source prefix expression involving `$<` and `$(srcdir)`. If generated Makefile contents change shape in adjacent Autoconf/Automake output, this sed cleanup may become ineffective.
- The `libtool` generation path first moves `${ofile}T` to `$ofile`, then appends the CXX tag config to `$ofile`. A failure during the final append could leave an executable but incomplete libtool script.
- The `config.status` execution path redirects fd 5 to `/dev/null` and then reopens `config.log`; interruption around that section could leave logging behavior different for later shell cleanup.

## Unresolved Cross-Chunk References

- The beginning of this chunk relies on prior code that created `conf$$subs.sh`, `conf$$subs.awk`, and `ac_delim_num`. The exact list of `@VAR@` substitutions is outside this range.
- The values and registration points for `$CONFIG_FILES`, `$CONFIG_HEADERS`, `$CONFIG_COMMANDS`, and `$config_headers` are outside this range. This chunk shows their execution but not where each tag was declared.
- All `lt_*`, CXX tag, host/build, compiler, linker, archive, and hardcode variables used to write libtool were computed earlier in the configure script.
- `as_fn_error`, `as_fn_exit`, `as_fn_append`, `as_fn_mkdir_p`, `as_dirname`, and other Autoconf helper implementations are defined earlier.
- The content and behavior of `${multi_basedir}/config-ml.in` is not visible here but is central to `default-1` and Makefile multilib postprocessing.
- The content of `$ac_aux_dir/ltmain.sh` is not visible here. This chunk splices generated helper functions between sections of `ltmain.sh`, so the final libtool behavior depends on that external script.
- The input templates for all generated Makefiles, headers, scripts, and libtool outputs are outside the chunk.

## Research Notes

This chunk is generated shell, not hand-maintained library code. The practical API surface is the generated `config.status` behavior and generated `libtool` script, rather than callable C/C++ functions. The most important maintenance concern is preserving Autoconf/Libtool quoting and ordering: file/header substitution machinery must be written before the dispatcher runs, libtool must be assembled from both generated config variables and `ltmain.sh`, and libstdc++ Makefile postprocessing must occur after each Makefile is instantiated.
