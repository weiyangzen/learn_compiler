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
