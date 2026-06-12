# Research: sources/gcc/libcpp/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f0aac9792925_0001: lines 1-8949
- chunk_49d8dc51ac2f_0002: lines 8950-10833

## Synthesized Findings

### chunk_f0aac9792925_0001 lines 1-8949

# Chunk Research: chunk_f0aac9792925_0001

Source path: `sources/gcc/libcpp/configure`  
Line range: 1-8949

## Scope And Purpose

This chunk is the first 8,949 lines of the generated GNU Autoconf 2.69 `configure` script for GCC's `libcpp`/`cpplib` component. It covers M4sh startup, command-line parsing, package identity, reusable probe helpers, log/cache setup, canonical build/host/target discovery, compiler/tool detection, warning/dependency configuration, core header/type/function tests, NLS/gettext/libiconv discovery, and the beginning of a C++-side iconv probe. The chunk stops in the middle of the second `iconv` working-test block; config header generation, `config.status` emission, later GCC-specific options, CET/valgrind checks, and final output actions are outside this range.

## Visible APIs And Entry Points

- Shell entry point: executing `sources/gcc/libcpp/configure` runs this script under `/bin/sh` or a re-executed compatible shell chosen through `CONFIG_SHELL`.
- User-facing options parsed in this chunk include standard Autoconf installation/system options plus cpplib-specific knobs listed in `ac_user_opts`: `--enable-largefile`, `--enable-werror-always`, `--enable-nls`, `--with-gnu-ld`, `--enable-rpath`, `--with-libiconv-prefix`, `--with-libiconv-type`, `--with-libintl-prefix`, `--with-libintl-type`, `--enable-maintainer-mode`, `--enable-checking`, `--enable-canonical-system-headers`, `--enable-host-shared`, `--enable-host-pie`, `--enable-cet`, and `--enable-valgrind-annotations`. Several are only parsed/listed here and are acted on after this chunk.
- Public build outputs accumulated for substitution include `CC`, `CFLAGS`, `CXX`, `CXXFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `OBJEXT`, `EXEEXT`, `INSTALL_*`, `WARN_PEDANTIC`, `warn`, `c_warn`, `noexception_flags`, `WERROR`, `CXXDEPMODE`, NLS/gettext variables, `LIBICONV`, `LIBINTL`, `LTLIBICONV`, `LTLIBINTL`, `INTLLIBS`, and host/build/target triplet components.
- Generated helper functions visible in this chunk:
  - `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error` provide portable shell primitives.
  - `ac_fn_c_try_compile`, `ac_fn_c_try_cpp`, `ac_fn_c_try_link`, `ac_fn_c_try_run`, `ac_fn_c_check_header_mongrel`, `ac_fn_c_check_header_compile`, `ac_fn_c_check_type`, `ac_fn_c_find_uintX_t`, `ac_fn_c_compute_int`, `ac_fn_c_check_func`, and `ac_fn_c_check_decl` implement reusable C probes.
  - `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, and `ac_fn_cxx_try_run` implement reusable C++ probes.

## Control Flow

1. Lines 1-285 bootstrap a portable shell environment: normalize zsh/POSIX mode, build reliable echo helpers, set locale and `IFS`, locate the script path, sanitize environment variables, possibly re-execute with `CONFIG_SHELL`, and choose a usable Bourne-compatible shell if the current one is insufficient.
2. Lines 286-626 define shell helpers, path/name transformation helpers, package identity (`cpplib`), the source sentinel `ucnid.h`, and default C include text used by later probes.
3. Lines 626-1297 declare substitution variables, precious environment variables, option defaults, installation directory defaults, and the main command-line parser. The parser accepts abbreviated standard options, validates `--enable-*`/`--with-*` names, stores unrecognized options for diagnostics, normalizes directory arguments, infers early cross-compiling state from `--host`, and locates `srcdir`.
4. Lines 1303-1499 print `--help`, recursive help, and `--version` output. This is a terminal path: help/version exits before any compiler probing.
5. Lines 1500-2289 define generated compile/link/preprocess/run/check helper functions used throughout the rest of the script.
6. Lines 2290-2662 open `config.log`, record platform/PATH information, preserve command-line arguments for `config.status`, install cleanup traps, initialize `confdefs.h`, source optional site files, load or create the cache file, and reject cache reuse when precious variables changed.
7. Lines 2664-2816 begin the main body: select C probe commands, find auxiliary scripts (`install-sh`, `config.guess`, `config.sub`), canonicalize build/host/target triplets, and set a target-prefixed program prefix when appropriate.
8. Lines 2817-4305 detect core programs and C/C++ toolchains: `make`, BSD-compatible `install`, C compiler, executable/object suffixes, cross-compile status, GNU C/C++ status, `-g`, C89 mode, C++ compiler, C preprocessor, and grep/egrep.
9. Lines 4306-4968 run baseline header and platform checks: ANSI headers, common system headers, Minix/POSIX extension defines, large-file support flags/macros, and maintainer tools (`aclocal`, `autoconf`, `autoheader`, `ETAGS`).
10. Lines 4969-5238 compute warning-related substitutions and dependency output setup: general C warning flags, C-only warning flags, pedantic flags, C++ exception/RTTI suppression flags, `--enable-werror-always`, `DEPDIR`, and a pending `depdir` config command.
11. Lines 5241-5360 validate the C++ compiler and select Automake dependency mode for `CXX` using `depcomp`; configure aborts if no usable dependency style is found.
12. Lines 5361-6409 check headers, endianness, `const`, `inline`, obstacks, core typedefs, `uint64_t`, `struct tm`, sizes, function declarations, `alloca`, and common library functions. Results are written to `confdefs.h` and `LIBOBJS`.
13. Lines 6410-8688 initialize gettext/NLS support: check `nl_langinfo(CODESET)`, locate GNU `msgfmt`, `gmsgfmt`, `xgettext`, and `msgmerge`; find linker/rpath behavior; build `LIBICONV`/`LTLIBICONV`; use either a sibling gettext build or bundled gettext logic; check macOS CoreFoundation helpers; test GNU gettext in libc or libintl; set `USE_NLS`, `ENABLE_NLS`, `HAVE_GETTEXT`, `HAVE_DCGETTEXT`, catalog variables, `INTLLIBS`, and gettext installation suffixes.
14. Lines 8689-8949 switch to C++ mode and start a C++ iconv probe because Solaris/g++ can expose a different `iconv()` prototype. The chunk ends before this probe completes.

## State And Data Mutations

- Environment and shell state: `LC_ALL=C`, `LANGUAGE=C`, `SHELL`, `PATH_SEPARATOR`, sanitized `BASH_ENV`/`ENV`, and file descriptors `5` (`config.log`) and `6` (user-visible output) are established.
- Configuration state accumulates in `confdefs.h`. This chunk can define package macros, `STDC_HEADERS`, `HAVE_*` headers/functions/declarations, extension feature macros, large-file macros, byte-order macros, type fallbacks, `HAVE_OBSTACK`, `ENABLE_NLS`, gettext macros, and `SIZEOF_*` values.
- Cache state uses `ac_cv_*`, `gcc_cv_*`, `am_cv_*`, `gt_cv_*`, `acl_cv_*`, and `nls_cv_*` shell variables loaded from or written to the selected cache file later.
- Build substitution state is accumulated in shell variables listed in `ac_subst_vars`; these are not emitted to generated files inside this chunk.
- Temporary state is created and removed repeatedly as `conftest.*`, `conf$$.*`, `.tst`, `conftest.dir`, `messages.po`, and test executables/objects.
- `LIBOBJS` may gain fallback objects, notably `obstack.$ac_objext` and potentially `alloca.$ac_objext`, when system support is missing.
- NLS/linker state is mutable and order-sensitive: `CPPFLAGS`, `LIBS`, `LIBICONV`, `LTLIBICONV`, `LIBINTL`, `LTLIBINTL`, `INCICONV`, `INCINTL`, rpath directories, and gettext source selection are updated by nested library discovery loops.

## Dependencies

- External shell/tools: POSIX-ish shell, `sed`, `expr`, `tr`, `grep`, `sort`, `hostname`/`uname`, `ls`, `mkdir`, `rm`, `chmod`, `ln`, `cp`, `basename`, `dirname`, `make`, and optionally GNU `grep`/`egrep`.
- GCC build auxiliary scripts: `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, `missing`, `depcomp`, `config.rpath`, and optionally `mkinstalldirs`.
- Source-tree dependencies: `ucnid.h` is the source-directory sentinel; `obstack.h` is included in the obstack probe; `po/*.gmo` and `po/*.po` determine installable translation catalogs; `../gettext/uninstalled-config.sh` can override bundled gettext probing.
- Toolchain dependencies: C compiler, C++ compiler, preprocessor, linker, object/executable suffix behavior, dependency-generation support, supported warning flags, and runtime ability to execute test programs unless cross-compiling.
- Optional library/platform dependencies: `iconv`, GNU `libiconv`, GNU gettext in libc or `libintl`, macOS CoreFoundation/CoreServices, large-file support, standard headers/types/functions, and host-specific rpath semantics.

## Risks And Edge Cases

- This file is generated. Manual edits to `configure` are high risk unless mirrored in `configure.ac`/M4 inputs; regeneration can overwrite changes.
- The script runs many compiler/linker/test executables and sources site/cache files. Malformed cache/site content or changed precious variables intentionally aborts configuration to avoid inconsistent builds.
- Cross-compiling changes semantics: some runtime probes switch to compile-time inference or hard-coded guesses, notably endianness, `sizeof` computations, and iconv behavior. Incorrect cache presets can misconfigure target assumptions.
- The command-line parser supports abbreviated options; adding new options can create ambiguous or unexpectedly accepted spellings.
- Dependency-mode detection is a hard failure if `depcomp` is missing or no C++ dependency mode works, making auxiliary-script availability part of the build contract.
- NLS/gettext/libiconv discovery mutates `CPPFLAGS`/`LIBS` and rpath/link flags through nested dependency processing. Incorrect `.la` dependency data or unusual `LDFLAGS` can leak paths or choose the wrong static/shared library.
- The `gcc_cv_type_uchar` probe appears to set `ac_cv_type_uchar` in the uncached branch while later printing `gcc_cv_type_uchar`; this generated-code inconsistency is visible in this chunk and could affect cached reporting or macro definition behavior.
- The line-range boundary cuts through the C++ iconv test. Any conclusion about final `am_func_iconv`, `ICONV_CONST`, or `LIBICONV` C++ behavior requires the next chunk.

## Unresolved Cross-Chunk References

- The C++ iconv probe that begins at line 8689 is incomplete at line 8949; later lines decide whether C++ iconv is usable and what macros/substitutions result.
- Options parsed or advertised here but implemented after line 8949 include maintainer mode, checking categories, canonical system headers, host shared/PIE, CET, valgrind annotations, and final output generation.
- `ac_config_commands` contains `depdir` and `default-1` entries by this point, but the actual `config.status` script and command execution are later.
- `ac_subst_vars` and `confdefs.h` are populated here but not written into `Makefile`, `config.h`, or other generated outputs until the post-8949 output phase.
- Final cache-save behavior, `config.status` creation, and cleanup trap completion are outside this chunk, so this report cannot verify final emitted files or exit-path behavior.


### chunk_49d8dc51ac2f_0002 lines 8950-10833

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

