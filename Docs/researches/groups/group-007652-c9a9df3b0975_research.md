## `sources/systemtap/m4/ax_cxx_compile_stdcxx.m4`
Purpose: autoconf-archive macro `AX_CXX_COMPILE_STDCXX` probes baseline C++11/C++14 support and appends the first working `-std=` switch to `CXX`. Important symbols: `HAVE_CXX11`/`HAVE_CXX14`, `ax_cv_cxx_compile_cxx$1*` cache vars, `_AX_CXX_COMPILE_STDCXX_testbody_*` feature test programs. Dependencies: Autoconf/M4 primitives plus C++ compiler behavior. Integration role: gates whether `main.cxx` and the translator build can rely on modern C++ syntax. Risks/study notes: C++17 is explicitly rejected here; probe success depends on compile-only feature coverage, not full library/runtime conformance.

## `sources/systemtap/m4/codeset.m4`
Purpose: `AM_LANGINFO_CODESET` checks whether `<langinfo.h>` and `nl_langinfo(CODESET)` link. Important symbols: cache var `am_cv_langinfo_codeset`, define `HAVE_LANGINFO_CODESET`. Dependencies: libc locale interfaces. Integration role: feeds gettext/intl code that needs runtime character-set discovery. Risks/study notes: link-only probe says nothing about correctness of returned codeset names.

## `sources/systemtap/m4/extern-inline.m4`
Purpose: `gl_EXTERN_INLINE` injects config-header macros that normalize `extern inline` semantics across compilers and broken system headers. Important symbols: `_GL_INLINE`, `_GL_EXTERN_INLINE`, `_GL_EXTERN_INLINE_IN_USE`, `_GL_INLINE_HEADER_BEGIN/END`, `_GL_EXTERN_INLINE_STDHEADER_BUG`. Dependencies: compiler predefined macros like `__GNUC_STDC_INLINE__`, platform macros for Apple/FreeBSD/DragonFly/Sun/HP-UX. Integration role: shared gnulib/gettext inline-header portability layer used by generated `config.h`. Risks/study notes: this is policy-heavy and platform-fragile; wrong detection can cause ODR/linkage bugs or header incompatibilities.

## `sources/systemtap/m4/fcntl-o.m4`
Purpose: `gl_FCNTL_O_FLAGS` runtime-tests whether `O_NOATIME` and `O_NOFOLLOW` actually work, not just whether they compile. Important symbols: `HAVE_WORKING_O_NOATIME`, `HAVE_WORKING_O_NOFOLLOW`, cache var `gl_cv_header_working_fcntl_h`. Dependencies: `open`, `symlink`, `stat`, `read`, `sleep`, `fcntl.h`, and runnable test binaries. Integration role: hardens gettext/intl file handling against kernels/libcs that expose unusable flags. Risks/study notes: cross-compiling pessimistically disables both flags; the Windows fallback branch contains a suspicious `# defined sleep(n)` typo in the provided snippet.

## `sources/systemtap/m4/gettext.m4`
Purpose: top-level `AM_GNU_GETTEXT` orchestration for deciding between bundled gettext, libc gettext, external `libintl`, or no NLS. Important symbols: `BUILD_INCLUDED_LIBINTL`, `USE_INCLUDED_LIBINTL`, `LIBINTL`, `LTLIBINTL`, `POSUB`, `CATOBJEXT`, `ENABLE_NLS`, `gt_func_gnugettext_*`. Dependencies: many subordinate macros (`AM_PO_SUBDIRS`, `AM_INTL_SUBDIR`, `AM_ICONV_LINKFLAGS_BODY`, `gt_INTL_MACOSX`, `AM_NLS`, `AC_LIB_*`). Integration role: central configure-time NLS decision point that later affects `main.cxx` locale initialization under `#if ENABLE_NLS`. Risks/study notes: large, stateful, and cache-sensitive; behavior changes across `external`/`use-libtool`/`no-libtool` modes and can be hard to reason about when cross-compiling or mixing custom prefixes.

## `sources/systemtap/m4/glibc2.m4`
Purpose: `gt_GLIBC2` checks for GNU libc version 2+ excluding uClibc. Important symbols: cache var `ac_cv_gnu_library_2`, substituted shell var `GLIBC2`. Dependencies: `<features.h>` macros `__GNU_LIBRARY__`, `__GLIBC__`, `__UCLIBC__`. Integration role: low-level feature selector used by intl/gettext portability code. Risks/study notes: preprocess-only probe; alternate libcs emulating glibc headers may still behave differently.

## `sources/systemtap/m4/glibc21.m4`
Purpose: `gl_GLIBC21` detects glibc >= 2.1 or uClibc. Important symbols: cache var `ac_cv_gnu_library_2_1`, substituted `GLIBC21`. Dependencies: `<features.h>` macros. Integration role: another intl portability switch for newer libc behaviors. Risks/study notes: broad “yes” for any uClibc may overapproximate capability.

## `sources/systemtap/m4/iconv.m4`
Purpose: detects `iconv`, link flags, ABI signature, and several known runtime bugs. Important symbols: `AM_ICONV_LINKFLAGS_BODY`, `AM_ICONV_LINK`, `AM_ICONV`, `LIBICONV`, `LTLIBICONV`, `ICONV_CONST`, `HAVE_ICONV`, cache vars `am_cv_func_iconv*`. Dependencies: `AC_LIB_LINKFLAGS_BODY([iconv])`, host triplet, runnable iconv tests. Integration role: supplies charset-conversion support to gettext/intl and config header ABI fixes. Risks/study notes: runtime probes are comprehensive but cross-compilation falls back to guesses; the `iconv` prototype difference is ABI-relevant for any caller headers.

## `sources/systemtap/m4/intdiv0.m4`
Purpose: `gt_INTDIV0` determines whether integer division by zero raises `SIGFPE`. Important symbols: `INTDIV0_RAISES_SIGFPE`, cache var `gt_cv_int_divbyzero_sigfpe`. Dependencies: signal handling, runnable test binary, host CPU/OS heuristics. Integration role: supports gnulib/gettext arithmetic portability code paths. Risks/study notes: intentionally guesses on some platforms to avoid crash dialogs or cross-compile blockers.

## `sources/systemtap/m4/intl.m4`
Purpose: `AM_INTL_SUBDIR` and `gt_INTL_SUBDIR_CORE` collect the full prerequisite matrix for building bundled `intl/`; `gt_GL_ATTRIBUTE` provides fallback attribute macros. Important symbols: many `AC_REQUIRE`s, `INTL_DEFAULT_VERBOSITY`, `WOE32DLL`, `WOE32`, `LTLIBC`, lock macro renames via `AH_BOTTOM`, `HAVE_BUILTIN_EXPECT`. Dependencies: large configure stack including glibc probes, iconv, locking, visibility, size/int type checks, bison. Integration role: this is the bundled gettext/libintl build contract used if system gettext is not chosen. Risks/study notes: high coupling and macro side effects; header macro renaming is subtle and directly affects symbol namespaces in generated sources.

## `sources/systemtap/m4/intldir.m4`
Purpose: marker macro `AM_GNU_GETTEXT_INTL_SUBDIR` tells gettext logic that an `intl/` directory is available. Important symbols: empty `AC_DEFUN`. Dependencies: Autoconf only. Integration role: feature flag for bundled intl selection. Risks/study notes: behavior is entirely by presence; easy to miss because it has no body.

## `sources/systemtap/m4/intlmacosx.m4`
Purpose: `gt_INTL_MACOSX` tests whether CoreFoundation APIs needed by gettext are available and sets extra link flags. Important symbols: `HAVE_CFPREFERENCESCOPYAPPVALUE`, `HAVE_CFLOCALECOPYCURRENT`, `INTL_MACOSX_LIBS`. Dependencies: CoreFoundation headers and framework linker flags. Integration role: augments gettext/libintl linkage on macOS. Risks/study notes: Apple-specific link syntax is embedded here; only link availability is tested.

## `sources/systemtap/m4/intmax.m4`
Purpose: `gt_TYPE_INTMAX_T` checks whether `intmax_t` exists in available integer headers. Important symbols: `HAVE_INTMAX_T`, cache var `gt_cv_c_intmax_t`. Dependencies: `gl_AC_HEADER_INTTYPES_H`, `gl_AC_HEADER_STDINT_H`, standard integer headers. Integration role: supports bundled intl portability code. Risks/study notes: no replacement typedef is provided here; consumers must handle absence via other macros.

## `sources/systemtap/m4/inttypes-pri.m4`
Purpose: `gt_INTTYPES_PRI` verifies whether `PRI*` macros from `<inttypes.h>` are usable string literals. Important symbols: `PRI_MACROS_BROKEN`, substituted shell var of same name, cache var `gt_cv_inttypes_pri_broken`. Dependencies: `<inttypes.h>`. Integration role: protects formatting code in intl from broken AIX-style headers. Risks/study notes: narrow probe but ABI-impactful where format macros are embedded in public headers or message formatting code.

## `sources/systemtap/m4/inttypes_h.m4`
Purpose: `gl_AC_HEADER_INTTYPES_H` checks whether `<inttypes.h>` coexists with `<sys/types.h>` and declares `uintmax_t`. Important symbols: `HAVE_INTTYPES_H_WITH_UINTMAX`, cache var `gl_cv_header_inttypes_h`. Dependencies: compile test only. Integration role: foundational integer-header capability used by other type macros. Risks/study notes: “exists” here really means “usable for this specific combination.”

## `sources/systemtap/m4/lcmessage.m4`
Purpose: `gt_LC_MESSAGES` tests whether `<locale.h>` defines `LC_MESSAGES`. Important symbols: `HAVE_LC_MESSAGES`, cache var `gt_cv_val_LC_MESSAGES`. Dependencies: locale headers/linker. Integration role: gettext runtime feature selection. Risks/study notes: compile/link presence does not guarantee meaningful locale-message catalogs at runtime.

## `sources/systemtap/m4/lib-ld.m4`
Purpose: linker discovery helpers `AC_LIB_PROG_LD_GNU` and `AC_LIB_PROG_LD`, derived from libtool, locate `ld` and classify GNU vs non-GNU. Important symbols: `LD`, `with_gnu_ld`, cache vars `acl_cv_prog_gnu_ld`, `acl_cv_path_LD`. Dependencies: `AC_PROG_CC`, canonical host, PATH scanning, `$CC -print-prog-name=ld`. Integration role: prerequisite for `config.rpath` and library path hardcoding in later `AC_LIB_*` macros. Risks/study notes: shell/path canonicalization is platform-sensitive; wrong linker classification propagates into rpath behavior.

## `sources/systemtap/m4/lib-link.m4`
Purpose: library search/rpath framework (`AC_LIB_LINKFLAGS`, `AC_LIB_HAVE_LINKFLAGS`, `AC_LIB_RPATH`, `AC_LIB_LINKFLAGS_BODY`, etc.) used by gettext/iconv/pth detection. Important symbols: computed `LIB*`, `LTLIB*`, `INC*`, `HAVE_LIB*`, rpath variables from `config.rpath`. Dependencies: `AC_LIB_PROG_LD`, `AC_LIB_PREPARE_MULTILIB`, libtool `.la` parsing, filesystem scanning. Integration role: central dependency-resolution machinery for nontrivial external libraries. Risks/study notes: this is one of the highest-complexity m4 files here; behavior depends on platform rpath rules, `.la` metadata, and search-order subtleties.

## `sources/systemtap/m4/lib-prefix.m4`
Purpose: prefix-handling helpers add include/lib search paths based on installation prefixes and multilib layout. Important symbols: `AC_LIB_PREFIX`, `AC_LIB_PREPARE_PREFIX`, `AC_LIB_WITH_FINAL_PREFIX`, `AC_LIB_PREPARE_MULTILIB`, `acl_libdirstem`. Dependencies: compiler search-dir output, host OS rules, Autoconf variables `prefix`/`exec_prefix`. Integration role: shared utility for later library probes to honor user prefixes and 64-bit libdir conventions. Risks/study notes: multilib inference relies on compiler search paths and Solaris-specific heuristics; misdetection shifts all downstream library lookups.

## `sources/systemtap/m4/lock.m4`
Purpose: `gl_LOCK` detects pthread read-write locks and recursive mutex support, then exposes lock prerequisites. Important symbols: `HAVE_PTHREAD_RWLOCK`, `HAVE_PTHREAD_MUTEX_RECURSIVE`, `gl_PREREQ_LOCK`. Dependencies: `gl_THREADLIB`, `<pthread.h>`, compile tests with platform exclusions. Integration role: enables bundled intl locking implementation when threaded builds are chosen. Risks/study notes: several explicit platform blacklists show prior false positives; this is capability detection, not a full stress test.

## `sources/systemtap/m4/longlong.m4`
Purpose: faster/safer checks for `long long int` and `unsigned long long int`, with a shared runtime snippet `_AC_TYPE_LONG_LONG_SNIPPET`. Important symbols: `HAVE_LONG_LONG_INT`, `HAVE_UNSIGNED_LONG_LONG_INT`, cache vars `ac_cv_type_*`. Dependencies: C99 support level, compile/link/run tests. Integration role: integer portability layer used by type macros and intl code. Risks/study notes: deliberately rejects “works but only 32-bit” implementations; runtime shift/division tests are ABI-significant.

## `sources/systemtap/m4/nls.m4`
Purpose: `AM_NLS` parses `--disable-nls` and exports `USE_NLS`. Important symbols: `USE_NLS`. Dependencies: Autoconf option handling only. Integration role: top-level switch consumed by gettext and later by `main.cxx` via `ENABLE_NLS`. Risks/study notes: simple macro, but it is the root user-facing toggle for all i18n behavior.

## `sources/systemtap/m4/pkg.m4`
Purpose: pkg-config integration macros (`PKG_PROG_PKG_CONFIG`, `PKG_CHECK_MODULES`, `PKG_CHECK_EXISTS`, `PKG_CHECK_VAR`, install-dir helpers). Important symbols: `PKG_CONFIG`, `${PREFIX}_CFLAGS`, `${PREFIX}_LIBS`, `_PKG_CONFIG`, `_PKG_SHORT_ERRORS_SUPPORTED`. Dependencies: external `pkg-config` tool and its environment variables. Integration role: generic configure-time discovery path for libraries not handled by the gettext/lib-link stack. Risks/study notes: first-call ordering matters because of `AC_REQUIRE`; failures can be user-environment rather than source issues.

## `sources/systemtap/m4/po.m4`
Purpose: `AM_PO_SUBDIRS` and `AM_POSTPROCESS_PO_MAKEFILE` set up translation catalog tooling and generate `po/Makefile`/`POTFILES`-derived data. Important symbols: `GETTEXT_MACRO_VERSION`, `MSGFMT[_015]`, `GMSGFMT[_015]`, `XGETTEXT[_015]`, `MSGMERGE`, `localedir`, `XGETTEXT_EXTRA_OPTIONS`, plus generated `POFILES`, `CATALOGS`, etc. Dependencies: gettext toolchain executables, sed, mkdir/install tools, config.status hooks. Integration role: build-system automation for translation catalogs and multiple catalog formats. Risks/study notes: heavy shell/text generation logic; subtle quoting/path issues can break dist or translation refresh flows.

## `sources/systemtap/m4/printf-posix.m4`
Purpose: `gt_PRINTF_POSIX` checks whether `printf` supports positional parameters like `%2$d`. Important symbols: `HAVE_POSIX_PRINTF`, cache var `gt_cv_func_printf_posix`. Dependencies: runnable test program and host-based guesses. Integration role: informs intl formatting fallback decisions. Risks/study notes: cross-compiling uses OS heuristics; positional-format support is critical for translated message ordering.

## `sources/systemtap/m4/progtest.m4`
Purpose: `AM_PATH_PROG_WITH_TEST` searches PATH for a program that also passes a caller-supplied validation command. Important symbols: cache var `ac_cv_path_$1`, `PATH_SEPARATOR`, `ac_executable_p`. Dependencies: shell execution, filesystem executability rules. Integration role: reused by `po.m4` to reject non-GNU or too-old gettext utilities. Risks/study notes: test command is caller-provided shell code, so quoting and side effects matter.

## `sources/systemtap/m4/size_max.m4`
Purpose: `gl_SIZE_MAX` ensures `SIZE_MAX` exists, synthesizing a preprocessor-friendly expression when absent. Important symbols: `SIZE_MAX`, cache var `gl_cv_size_max`, fallback `AC_COMPUTE_INT` shim. Dependencies: `<limits.h>`, optional `<stdint.h>`, `sizeof(size_t)` computations. Integration role: prerequisite for `xsize.h`-style safe size arithmetic in bundled code. Risks/study notes: fallback assumes `size_t` is no wider than `unsigned long`; that is reasonable here but still an explicit assumption.

## `sources/systemtap/m4/stdint_h.m4`
Purpose: `gl_AC_HEADER_STDINT_H` checks whether `<stdint.h>` is usable with `<sys/types.h>` and provides `uintmax_t`. Important symbols: `HAVE_STDINT_H_WITH_UINTMAX`, cache var `gl_cv_header_stdint_h`. Dependencies: compile test only. Integration role: foundational integer-header capability used by later type macros. Risks/study notes: same pattern as `inttypes_h.m4`; “has header” is narrower than “all stdint semantics are correct.”

## `sources/systemtap/m4/threadlib.m4`
Purpose: full thread-library selection logic for POSIX, Solaris threads, GNU Pth, or Windows; also manages weak-symbol use and required CPPFLAGS. Important symbols: `gl_THREADLIB_EARLY`, `gl_THREADLIB`, `LIBTHREAD`, `LTLIBTHREAD`, `LIBMULTITHREAD`, `USE_POSIX_THREADS`, `USE_SOLARIS_THREADS`, `USE_PTH_THREADS`, `USE_WINDOWS_THREADS`, `PTHREAD_IN_USE_DETECTION_HARD`. Dependencies: host OS heuristics, pthread headers/libs, `AC_LIB_LINKFLAGS([pth])`, weak-symbol tests. Integration role: shared threading portability layer feeding `lock.m4` and bundled intl. Risks/study notes: extremely branchy and historically tuned; incorrect weak-symbol or flag selection can cause silent runtime thread misdetection.

## `sources/systemtap/m4/uintmax_t.m4`
Purpose: `gl_AC_TYPE_UINTMAX_T` defines `uintmax_t` if neither `<stdint.h>` nor `<inttypes.h>` provide it. Important symbols: fallback typedef macro `uintmax_t`, `HAVE_UINTMAX_T`. Dependencies: header probes plus `AC_TYPE_UNSIGNED_LONG_LONG_INT`. Integration role: integer portability backstop for intl and related code. Risks/study notes: defining a fundamental typedef in `config.h` is invasive; consumers must include order carefully.

## `sources/systemtap/m4/visibility.m4`
Purpose: `gl_VISIBILITY` checks support for `-fvisibility=hidden` and GCC visibility attributes. Important symbols: `CFLAG_VISIBILITY`, `HAVE_VISIBILITY`, cache vars `gl_cv_cc_vis_werror`, `gl_cv_cc_visibility`. Dependencies: GCC-like compiler behavior and compile tests. Integration role: enables hidden/default symbol-visibility optimization for bundled intl or other C objects. Risks/study notes: warnings are promoted with `-Werror` to avoid false positives; still compiler-family specific.

## `sources/systemtap/m4/wchar_t.m4`
Purpose: `gt_TYPE_WCHAR_T` tests whether `<stddef.h>` provides `wchar_t`. Important symbols: `HAVE_WCHAR_T`, cache var `gt_cv_c_wchar_t`. Dependencies: compile test only. Integration role: wide-character portability prerequisite for intl. Risks/study notes: very narrow presence check, not behavior validation.

## `sources/systemtap/m4/wint_t.m4`
Purpose: `gt_TYPE_WINT_T` tests whether `<wchar.h>` provides `wint_t`, with include-order workarounds for old systems. Important symbols: `HAVE_WINT_T`, cache var `gt_cv_c_wint_t`. Dependencies: `<stddef.h>`, `<stdio.h>`, `<time.h>`, `<wchar.h>`. Integration role: wide-character portability prerequisite for intl. Risks/study notes: the explicit include ordering documents real historical header bugs worth remembering when touching wide-char code.

## `sources/systemtap/m4/xsize.m4`
Purpose: `gl_XSIZE` pulls in prerequisites for overflow-safe size helpers. Important symbols: `gl_SIZE_MAX` requirement and `AC_CHECK_HEADERS([stdint.h])`. Dependencies: `size_max.m4`. Integration role: small glue macro for bundled `xsize.h` support. Risks/study notes: no direct defines beyond delegated checks; easy to overlook because it is intentionally thin.

## `sources/systemtap/macros.systemtap.in`
Purpose: RPM macro template for installed systemtap data locations. Important symbols: `%_systemtap_tapsetdir`, `%_systemtap_datadir`, both substituted from `@pkgdatadir@`. Dependencies: RPM macro processing and configure substitution. Integration role: exposes canonical install paths to downstream RPM packaging of tapsets. Risks/study notes: packaging-sensitive; wrong `pkgdatadir` propagates to all consumers expecting tapset discovery under RPM macros.

## `sources/systemtap/main.cxx`
Purpose: main driver for the SystemTap translator/runtime pipeline, covering signal handling, library/user script parsing, semantic analysis, C/BPF translation, compilation, remote/server execution, privilege-separated run flow, and cleanup. Important symbols: `printscript`, `handle_interrupt`, `setup_signals`, `run_sdt_benchmark`, `passes_0_4`, `pass_5_1`, `pass_5_2`, `passes_1_5`, `passes_1_5_build_as`, `main`; globals `pending_interrupts`, `files`, `path_dir`; callbacks `collect_stp`/`collect_stpm`; many `systemtap_session` fields drive behavior (`dump_mode`, `runtime_mode`, `include_path`, cache options, signing, remote URIs, language server mode). Dependencies: large internal subsystem surface (`parse`, `elaborate`, `translate`, `buildrun`, cache, remote, NSS/client, BPF, language server, coverage DB), plus POSIX APIs, `<thread>`, gettext when enabled, and SDT probe macros. Integration role: this is the repository subset’s central executable entry point and phase orchestrator. Risks/study notes: very high complexity and statefulness; notable hotspots are duplicate tapset elimination, version/arch/runtime include-path expansion, server fallback, fork-based privilege separation, cache short-circuiting, and signal-handler behavior around nonblocking `stderr`. There are also ABI/build implications from `ENABLE_NLS`, `HAVE_LIBREADLINE`, `HAVE_LANGUAGE_SERVER_SUPPORT`, and `HAVE_BPF_DECLS`.

## `sources/systemtap/mdfour.c`
Purpose: standalone MD4 implementation used for SMB-style authentication hashing. Important symbols: round macros `F/G/H`, `ROUND1/2/3`, internal helpers `mdfour64`, `copy64`, `copy4`, streaming API `mdfour_begin`, `mdfour_update`, `mdfour_result`, one-shot `mdfour`. Dependencies: `stdint.h` types from `mdfour.h`, `memcpy`/`memset`. Integration role: reusable C utility implementation, likely consumed where legacy MD4 digests are required. Risks/study notes: code is intentionally simple, not hardened or optimized; `totalN` is 32-bit and the bit-length encoding uses only 32 bits, so very large-message handling diverges from full MD4 length semantics.

## `sources/systemtap/mdfour.h`
Purpose: public header for the MD4 state struct and API. Important symbols: `struct mdfour` fields `A/B/C/D`, `totalN`, `tail[64]`, `tail_len`; function prototypes for begin/update/result/one-shot hashing. Dependencies: `<stdint.h>`. Integration role: defines the binary/source interface for callers of `mdfour.c`. Risks/study notes: header exposes full mutable state layout, so callers can stack-allocate and stream updates, but that also freezes struct ABI for any consumers compiled against it.
