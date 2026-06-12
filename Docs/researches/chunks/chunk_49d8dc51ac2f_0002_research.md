# Chunk Research: chunk_49d8dc51ac2f_0002

Source path: `sources/gcc/libcpp/configure`  
Line range: 8950-10833

## Scope And Purpose

This chunk covers the final feature-result handling portion of `libcpp/configure` and the generated machinery that writes and invokes `config.status`. It begins in the tail of the iconv probe, then configures cpplib-specific options such as maintainer mode, checking, canonical system headers, x86 SSSE3, host PIC/PIE, Intel CET, and Valgrind annotations. The larger remainder is Autoconf 2.69 boilerplate that writes cache data, creates `config.status`, embeds substitution and header-generation scripts, and optionally runs `config.status` to instantiate `Makefile` and `config.h`.

## APIs And Generated Interfaces

The chunk writes preprocessor definitions into `confdefs.h`:

- `HAVE_ICONV` when the earlier iconv probe concluded that usable iconv support exists.
- `ICONV_CONST`, set to either empty or `const` depending on the detected iconv input-buffer signature.
- `PACKAGE`, derived from `PACKAGE_TARNAME`.
- `CHECKING_P`, always written as `1` or `0` based on `--enable-checking` parsing.
- `ENABLE_ASSERT_CHECKING` when assertion checking is enabled.
- `ENABLE_CANONICAL_SYSTEM_HEADERS` unless `--enable-canonical-system-headers=no`.
- `HAVE_SSSE3` for x86 targets when inline assembly using `pshufb` compiles.
- `ENABLE_VALGRIND_WORKAROUNDS` when explicit Valgrind annotations or Valgrind checking are enabled.

The chunk sets output substitution variables and build flags used later by generated files:

- `USED_CATALOGS` is either `$(CATALOGS)` or empty depending on NLS.
- `MAINT` is `#` unless maintainer mode is enabled.
- `PICFLAG` is `-fPIC`, `-fPIE`, or empty depending on `--enable-host-shared` and `--enable-host-pie`.
- `CET_HOST_FLAGS` becomes `-fcf-protection` only when CET is enabled and the enabled language set contains `jit`; otherwise it is cleared.
- `LIBOBJS` and `LTLIBOBJS` are normalized from `$LIBOBJS` into object and libtool-object lists.
- `DEFS` is set to `-DHAVE_CONFIG_H`.

It registers generated outputs:

- `ac_config_headers` gains `config.h:config.in`.
- `ac_config_files` gains `Makefile`.
- `CONFIG_STATUS` defaults to `./config.status`, is written as an executable shell script, and becomes the entry point for materializing files and headers.

The generated `config.status` script exposes command-line options including `--help`, `--version`, `--config`, `--quiet`, `--debug`, `--recheck`, `--file=FILE[:TEMPLATE]`, and `--header=FILE[:TEMPLATE]`. It accepts target tags for `depdir`, `default-1`, `config.h`, and `Makefile`.

## Control Flow

The chunk starts by finalizing iconv decisions. If iconv is available, it writes `HAVE_ICONV`; if a separate libiconv was not actually selected, it restores saved `CPPFLAGS` and clears `LIBICONV` and `LTLIBICONV`. If iconv works, it compiles a C++ test declaration to determine whether `iconv` accepts `char **` or `const char **` input buffers, then writes `ICONV_CONST`. It also prepares a human-readable iconv summary for later logging.

After switching the active test language back to C, the script writes cpplib package metadata and processes `--enable-maintainer-mode`. It then determines default checking policy from `../gcc/DEV-PHASE`: non-release or experimental trees default to broad checking, while release trees default to assertion checking only. The comma-separated `--enable-checking` list is parsed by temporarily extending `IFS`; each token toggles shell variables for misc, assertion, or Valgrind checking.

The target-specific SSSE3 probe runs only for `i?86-*` and `x86_64-*` targets. It compiles inline assembly and defines `HAVE_SSSE3` on success. Host shared and host PIE options are then translated into `PICFLAG`, with host-shared taking priority over host-PIE.

CET setup is more involved. `--enable-cet` accepts `yes`, `no`, or `auto`. On x86 Linux hosts, the script temporarily appends `-fcf-protection` and either auto-detects compiler/assembler support or enforces it for explicit `--enable-cet=yes`, with bootstrap-stage exceptions. It then temporarily links with `-fcf-protection=none -Wl,-z,ibt,-z,shstk` to decide whether CET-related linker flags are usable. For native builds it can run generated test programs to detect multi-byte NOP support and whether the host itself enforces CET; if CET is disabled on a CET-enabled host, configuration errors out. Cross-compiling skips runtime tests and assumes CET can be enabled when possible. Finally, CET flags are retained only for JIT-enabled language sets.

After Valgrind annotation handling, the Autoconf output phase begins. It writes `confcache`, filters unsafe newline-bearing cache variables, compares the new cache to `$cache_file`, and updates it atomically where possible. Then it normalizes default `prefix` and `exec_prefix`, rewrites `LIBOBJS`/`LTLIBOBJS`, and starts emitting `config.status`.

The generated `config.status` is built in stages: shell initialization, helper function definitions, path utilities, file/header target lists, option parsing, optional `--recheck` execution, log setup, initialization commands for NLS variables, target-tag mapping, temporary-directory setup, substitution script generation for `CONFIG_FILES`, macro-definition script generation for `CONFIG_HEADERS`, and finally a loop over file/header/command tags.

For `CONFIG_FILES`, `config.status` finds all input templates, calculates build/source directory variables, applies VPATH cleanup when building in place, applies datarootdir compatibility substitutions and warnings, pipes template text through sed and AWK substitution machinery, then writes the output file. For `CONFIG_HEADERS`, it emits a configure-input comment and runs `defines.awk` over the header template, replacing `#undef` and `#define` forms according to `confdefs.h`; unchanged headers are left in place.

Command targets handle dependency directory creation and gettext-style `po` Makefile generation. The `default-1` command scans `CONFIG_FILES`, special-cases `*/Makefile.in`, reads `POTFILES.in`, `LINGUAS`, `Makevars`, and `Rules-*`, computes `POFILES`, `GMOFILES`, `UPDATEPOFILES`, `DUMMYPOFILES`, and `CATALOGS`, then writes the corresponding `Makefile`. The `config.h` header command writes `stamp-h1`.

At the end, configure verifies that writing `config.status` succeeded. Unless `--no-create` was used, it temporarily closes the active `config.log` file descriptor, runs `$SHELL $CONFIG_STATUS` with `--quiet` if needed, reopens the log, and exits on failure. Finally it warns about unrecognized options when option checking is enabled.

## State And Data Flow

Important incoming state from earlier chunks includes `am_func_iconv`, `am_cv_lib_iconv`, `am_cv_func_iconv`, `am_save_CPPFLAGS`, `LIBICONV`, `LTLIBICONV`, language/compiler variables, `srcdir`, `target`, `host`, `enable_languages`, `enable_bootstrap`, `with_build_subdir`, `cache_file`, `LIBOBJS`, `ac_subst_vars`, `confdefs.h`, and Autoconf helper functions such as `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_cxx_try_compile`, `as_fn_error`, and `as_fn_append`.

The chunk mutates global shell state aggressively:

- Compiler mode switches from C++ back to C after the iconv signature probe.
- `CPPFLAGS`, `CFLAGS`, and `LDFLAGS` are saved and restored around feature probes.
- `IFS` is temporarily changed for comma-separated checking option parsing.
- `confdefs.h` accumulates all discovered C preprocessor macros.
- `confcache` and then `$cache_file` persist Autoconf cache variables.
- `config.status` is emitted incrementally through multiple heredocs and made executable.
- Temporary files such as `conftest.*`, `conf$$subs.*`, `confcache`, and directories like `confXXXXXX` are created and removed.
- File descriptors `5` and `6` are used for logging and user-visible output, then adjusted before invoking `config.status`.

The generated `config.status` has its own runtime state: option booleans (`ac_cs_recheck`, `ac_cs_silent`, `debug`), target lists (`CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_COMMANDS`), temporary paths (`tmp`, `ac_tmp`), substitution AWK tables (`S`, `D`, `P`), and derived directory variables for each output file.

## Dependencies

Runtime dependencies visible in this chunk include standard POSIX shell utilities and Autoconf-selected fallbacks: `sed`, `awk`, `grep`, `sort`, `diff`, `mv`, `rm`, `chmod`, `mkdir`, `mktemp`, `dirname`, `basename`, `expr`, `tr`, `ln`, `cp`, `hostname`, `uname`, and the configured C/C++ compiler and linker. CET and SSSE3 checks depend on assembler support for x86 instructions such as `pshufb`, `setssbsy`, and `endbr32`, plus compiler support for `-fcf-protection` options and linker support for `-z ibt` and `-z shstk`.

File dependencies include:

- `../gcc/DEV-PHASE` for release-vs-development default checking behavior.
- `config.in` as the header template for `config.h`.
- `Makefile.in` as the template for `Makefile`.
- `config.log`, `confdefs.h`, and `$cache_file` as Autoconf working outputs.
- `$ac_aux_dir/mkinstalldirs` for the `depdir` command.
- Optional gettext files under configured `po`-style directories: `POTFILES.in`, `LINGUAS`, `Makevars`, and `Rules-*`.

## Risks And Edge Cases

The CET detection path mixes compile, link, and native run tests. Native runtime checks can fail because of host CPU, kernel, loader, or toolchain behavior, not just compiler capability. Cross-compiling skips runtime verification and assumes CET support can be enabled when possible, which may produce binaries that behave differently on the eventual host.

Explicit `--enable-cet=yes` has bootstrap-sensitive behavior: unsupported compiler/assembler combinations may be tolerated for non-bootstrap or stage1/build-support contexts but are fatal for final bootstrap stages. This makes behavior depend on `enable_bootstrap`, `with_build_subdir`, and `../stage_current`, which are outside this chunk.

The iconv signature probe is compiled as C++ and then the script resets back to C. If earlier language setup or helper variables are wrong, this chunk can misdefine `ICONV_CONST`, which affects source compatibility with system iconv headers.

The cache-writing code intentionally discards cache variables containing newlines. This avoids malformed shell cache files but can hide unusual probe results, only warning when the variable name looks like a cache variable.

Generated `config.status` uses complex sed/AWK quoting and delimiter selection for substitutions. Values containing unusual shell, sed, AWK, newline, carriage-return, quote, or delimiter-like data are handled defensively, but this is a historically fragile area of Autoconf output generation.

The file-instantiation path removes the destination before moving the temporary output into place. A failure after removal but before a successful move can leave a missing output file. Header generation mitigates churn by comparing against the existing header first.

The gettext `default-1` command appends matching `Rules-*` files except backup-like names and rewrites `POTFILES`/`Makefile` when `POTFILES.in` exists. Its behavior depends on directory naming conventions and on `CONFIG_FILES` entries ending in `Makefile.in`, so unexpected template tags may bypass this logic.

`config.status` writes and runs shell code generated from many configure-time variables. The script quotes many values, but the overall trust model assumes normal Autoconf inputs and build-tree paths rather than hostile values.

## Unresolved Cross-Chunk References

The opening iconv branch is a continuation from an earlier chunk; this report can see the final `HAVE_ICONV`, `ICONV_CONST`, and summary handling but not the probes that set `am_func_iconv`, `am_cv_lib_iconv`, `am_cv_func_iconv`, `LIBICONV`, or `am_save_CPPFLAGS`.

Autoconf helper functions used for probes and errors, including `ac_fn_c_try_compile`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_cxx_try_compile`, `as_fn_error`, and `as_fn_append`, are defined before this range for the main configure script. This chunk also emits new copies of several helpers into `config.status`, but the currently executing helpers are external to the range.

Most substitution variables written into `config.status`, including `ac_subst_vars`, `INSTALL`, `AWK`, directory variables, NLS variables, and compiler settings, are established earlier. This chunk shows how those values are consumed, not their initial derivation.

The actual content of `config.in`, `Makefile.in`, gettext templates, and source files affected by the resulting `config.h` macros is outside this chunk. The semantic impact of defines such as `CHECKING_P`, `ENABLE_CANONICAL_SYSTEM_HEADERS`, `HAVE_SSSE3`, and `CET_HOST_FLAGS` must be resolved in downstream cpplib or GCC source chunks.

The script ends at line 10833 immediately after unrecognized-option warnings. Any final cleanup or exit behavior after this point, if present in the oversized source file, belongs to a later chunk.
