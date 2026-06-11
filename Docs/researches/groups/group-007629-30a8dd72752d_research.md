## `sources/pkg-config/glib/glib/gvarianttypeinfo.c`
Purpose: implements private `GVariantTypeInfo` caching and layout metadata used for efficient GVariant serialization/deserialization, especially constant-time tuple member lookup.

- Important symbols: `_GVariantTypeInfo` stores `fixed_size`, `alignment` as “alignment minus one”, and `container_class`; `ContainerInfo` adds `type_string` and `ref_count`; `ArrayInfo` stores `element`; `TupleInfo` stores `members` and `n_members`.
- Static configuration/data: `g_variant_type_info_basic_table[24]` hard-codes primitive type metadata; `g_variant_type_info_basic_chars[24][2]` maps those entries back to one-character type strings without per-entry string pointers.
- Tuple algorithm: `tuple_generate_table()` and `tuple_table_append()` compute `GVariantMemberInfo.{i,a,b,c}` so member start offsets can be derived from the nearest previous variable-sized item with `((prev_end + a) & b) | c`. `tuple_set_base_info()` derives tuple alignment and fixed-size status.
- Dependencies: relies on `gvarianttypeinfo.h`, `glib/gtestutils.h` for assertions, `gthread.h` for `GRecMutex`, `gslice.h` for allocation, `ghash.h` for the global canonicalization table, and `gvarianttype.*` APIs such as `g_variant_type_n_items()`, `g_variant_type_first()`, `g_variant_type_next()`, `g_variant_type_element()`.
- Integration role: central private runtime for sharing container type metadata across all live `GVariant` instances; arrays/maybes share element metadata, tuples/dict entries share precomputed member layout tables.
- Concurrency/lifetime: container infos are interned in global `g_variant_type_info_table`, protected by `g_variant_type_info_lock`; refs are atomic, but insertion/removal is lock-guarded.
- Risks: correctness depends on subtle alignment math and the “one less than power-of-two” encoding; `g_variant_type_info_element()` returns a borrowed pointer; ref/unref behavior differs for basic vs container types; global table teardown in `g_variant_type_info_unref()` assumes no concurrent late users after final removal.
- Study notes: empty tuple `()` is intentionally fixed-size `1` to avoid zero-sized-array pathologies; maybe types are treated like arrays for metadata purposes.

## `sources/pkg-config/glib/glib/gvarianttypeinfo.h`
Purpose: private header declaring the type-info API and the tuple member metadata contract used by `gvarianttypeinfo.c`.

- Important symbols: container discriminator chars `G_VARIANT_TYPE_INFO_CHAR_MAYBE`, `ARRAY`, `TUPLE`, `DICT_ENTRY`, `VARIANT`; opaque `GVariantTypeInfo`; `g_variant_type_info_get_type_char(info)` macro.
- `GVariantMemberInfo` is the key ABI-like layout structure here: `type_info`, `i`, `a`, `b`, `c`, and `ending_type` describe how to locate one tuple/dict-entry member within serialized bytes.
- Ending modes: `G_VARIANT_MEMBER_ENDING_FIXED`, `LAST`, `OFFSET` determine how a caller finds the member’s end once its start is known.
- Dependencies: includes `<glib/gvarianttype.h>` and uses GLib export macros like `GLIB_AVAILABLE_IN_ALL`.
- Integration role: exposes internal helper entry points for type-string lookup, alignment/fixed-size queries, element queries, tuple member inspection, and refcounted acquisition/release.
- Risks: comments describe a nontrivial serialized-layout contract; misuse of `member_info` or failure to respect borrowed-vs-owned semantics can corrupt deserialization logic.
- Study notes: the header documentation is unusually important because it explains the meaning of `i/a/b/c`, which the `.c` file only implements.

## `sources/pkg-config/glib/glib/gversion.c`
Purpose: defines GLib runtime version globals and the runtime compatibility checker.

- Important symbols: exported constants `glib_major_version`, `glib_minor_version`, `glib_micro_version`, `glib_interface_age`, `glib_binary_age`; function `glib_check_version()`.
- Core logic: `glib_check_version()` compares requested major/minor/micro against compile-time `GLIB_*` macros, collapsing minor+micro into `100 * minor + micro` and using `GLIB_BINARY_AGE` to allow compatible older micro targets.
- Dependencies: `config.h`, `gversion.h`, and version macros produced elsewhere.
- Integration role: supports configure/build checks and runtime ABI sanity checks for consumers compiled against one GLib version and linked against another.
- Risks: compatibility policy is encoded in the `effective_micro` arithmetic; callers must understand that “too new” can mean the caller was built against a library version outside the current binary-compatibility window.
- Study notes: all exported version globals are initialized directly from header macros, so this file couples library binary metadata to the build-time configuration that produced it.

## `sources/pkg-config/glib/glib/gversion.h`
Purpose: public declarations for runtime version globals and compile-time version checking.

- Important symbols: `glib_*_version` globals, `glib_check_version()`, and macro `GLIB_CHECK_VERSION(major,minor,micro)`.
- Header policy: guarded so only `<glib.h>` or GLib-internal builds may include it directly.
- Dependencies: `<glib/gtypes.h>` for base types/macros, `G_BEGIN_DECLS`/`G_END_DECLS`, and `GLIB_VAR`/`GLIB_AVAILABLE_IN_ALL`.
- Integration role: the split between `GLIB_CHECK_VERSION()` and `glib_check_version()` gives consumers both compile-time feature gating and runtime ABI checking.
- Risks: `GLIB_CHECK_VERSION()` checks header version only, not the linked library; code using it for runtime assumptions would be wrong.
- Study notes: the comment block explicitly contrasts compile-time macro values with runtime-exported globals.

## `sources/pkg-config/glib/glib/gversionmacros.h`
Purpose: defines preprocessor-level GLib version encoding, stable-version derivation, minimum/maximum supported API window, and availability/deprecation annotation macros.

- Important symbols: `G_ENCODE_VERSION(major,minor)`, `GLIB_VERSION_2_26` through `GLIB_VERSION_2_38`, `GLIB_VERSION_CUR_STABLE`, `GLIB_VERSION_PREV_STABLE`, `GLIB_VERSION_MIN_REQUIRED`, `GLIB_VERSION_MAX_ALLOWED`.
- Sanity checks: emits preprocessor errors if min required is newer than current stable, if max allowed is below min required, or if min required predates 2.26.
- Annotation layer: defines `GLIB_AVAILABLE_IN_ALL`, `GLIB_DEPRECATED_IN_X_Y`, `GLIB_DEPRECATED_IN_X_Y_FOR(f)`, and `GLIB_AVAILABLE_IN_X_Y` macros based on the selected min/max window.
- Dependencies: expects prior definition of `GLIB_MAJOR_VERSION`, `GLIB_MINOR_VERSION`, `GLIB_DEPRECATED`, `_GLIB_EXTERN`, `GLIB_UNAVAILABLE`, etc.
- Integration role: drives installed-header warnings and API visibility for downstream builds without changing runtime behavior.
- Risks: this header must be updated for each new stable minor release; stale macro sets would misclassify availability/deprecation windows.
- Study notes: odd minor versions are treated as development cycles, so `GLIB_VERSION_CUR_STABLE` points at the next even minor.

## `sources/pkg-config/glib/glib/gwakeup.c`
Purpose: implements `GWakeup`, a portable cross-thread wakeup primitive that integrates with `g_poll()`.

- Structure: platform split between `_WIN32` and non-Windows. Windows uses a manual-reset event `HANDLE`; Unix uses either `eventfd` or a nonblocking pipe pair in `struct _GWakeup { gint fds[2]; }`.
- Important symbols: `g_wakeup_new()`, `g_wakeup_get_pollfd()`, `g_wakeup_acknowledge()`, `g_wakeup_signal()`, `g_wakeup_free()`.
- Dependencies: intentionally avoids broad GLib header inclusion because this file is shared with GIO/tests; uses `gtypes.h`/`gpoll.h` or `<glib.h>`, plus `glib-unix.h`, `fcntl.h`, optional `<sys/eventfd.h>`, and Windows APIs.
- Integration role: internal signaling mechanism used by GLib main-loop/cancellation machinery to wake polling threads safely.
- Unix behavior: prefers `eventfd` when available; otherwise creates cloexec, nonblocking pipes. `g_wakeup_signal()` is written to be signal-handler-safe on Unix by using `write()` only.
- Risks: `g_wakeup_acknowledge()` drains by repeated `read()` until a short read; error handling is intentionally minimal and would silently stop on some non-EINTR failures. `g_wakeup_free()` warns polling must not still be active. Pipe mode writes one byte; eventfd mode writes `uint64_t`.
- Study notes: the “single include warnings” comment explains why include discipline here is stricter than typical GLib source files.

## `sources/pkg-config/glib/glib/gwakeup.h`
Purpose: private/public-ish declaration surface for `GWakeup`.

- Important symbols: opaque `GWakeup` and the five lifecycle/usage functions declared in the `.c` file.
- Dependencies: only includes `<glib/gpoll.h>`, keeping the contract small and poll-centric.
- Integration role: lets callers create a wakeup source, extract a `GPollFD`, signal it from another thread, and acknowledge readiness after polling.
- Risks: no annotations here describe ownership or thread rules, so callers must rely on the implementation/docs; lifetime of the returned `GPollFD` is tied to the `GWakeup`.
- Study notes: the API surface is intentionally tiny because the platform complexity is entirely hidden in `gwakeup.c`.

## `sources/pkg-config/glib/glib/gwin32.c`
Purpose: Win32-specific utility implementation for locale names, error messages, installation-directory discovery, Windows version querying, filename conversion, and one POSIX-compatibility shim.

- Important symbols: `g_win32_ftruncate()`, `g_win32_getlocale()`, `g_win32_error_message()`, `g_win32_get_package_installation_directory_of_module()`, deprecated `g_win32_get_package_installation_directory[_utf8]()` and `_subdirectory[_utf8]()`, `g_win32_get_windows_version()`, `g_win32_locale_filename_from_utf8()`.
- Dependencies: heavy Windows API usage (`GetThreadLocale`, `GetLocaleInfo`, `FormatMessageW`, `GetModuleFileNameW`, `GetModuleHandleW`, `GetVersion`, `GetShortPathNameW`), plus GLib conversion/string helpers and `gthreadprivate.h` for one-time init/locking utilities.
- Locale handling: `g_win32_getlocale()` prefers `LC_ALL`/`LC_MESSAGES`/`LANG` overrides, otherwise maps Windows locale components to Unix-style `lang_COUNTRY[@Script]`, with explicit Azeri/Serbian/Uzbek script special cases.
- Installation-path logic: `get_package_directory_from_module()` caches discovered module roots in a static `GHashTable`; module directories are normalized to parent if the leaf is `bin` or `lib`.
- ABI compatibility: on non-`_WIN64`, legacy functions convert between system codepage and UTF-8 to preserve older DLL ABI expectations.
- Risks: file comments admit Win32 code is not fully MT-safe; caching table lifetime is process-global with no teardown; deprecated package-parameter behavior is ignored except for warning emission; `MAX_PATH`-bounded buffers may truncate unusual paths.
- Study notes: this file mixes modern UTF-16-based Windows handling with older codepage-compatibility shims, which is why there are paired UTF-8 and non-UTF-8 entry points.

## `sources/pkg-config/glib/glib/gwin32.h`
Purpose: declares the Win32-specific GLib API surface and platform-gated compatibility macros.

- Important symbols: `g_win32_ftruncate()`, locale/error/path/version/filename helpers, deprecated installation-directory APIs, UTF-8 suffixed replacements, `G_WIN32_IS_NT_BASED()`, `G_WIN32_HAVE_WIDECHAR_API()`.
- Header policy: only valid via `<glib.h>` or GLib compilation; most declarations are further gated by `G_PLATFORM_WIN32` or `G_OS_WIN32`.
- Integration role: exposes Windows-only helpers while keeping them invisible on non-Windows targets.
- ABI detail: on `_WIN64`, macro aliases redirect the legacy non-suffixed installation-directory functions to the UTF-8 variants.
- Risks: platform macro layering is easy to misuse; some declarations exist only under `G_OS_WIN32`, while others are under `G_PLATFORM_WIN32`.
- Study notes: the long comment documents which MSVC/mingw headers provide POSIX-like functions, underscoring that GLib prefers UTF-8 wrappers instead of direct CRT calls.

## `sources/pkg-config/glib/glib/libcharset/Makefile.am`
Purpose: Automake fragment for building the vendored `libcharset` subset as a non-installed convenience library and generating auxiliary alias files.

- Important configuration: `AM_CPPFLAGS` injects `-DLIBDIR=\"$(libdir)\"` and `$(config_h_INCLUDES)`; `noinst_LTLIBRARIES += libcharset.la`; `libcharset_la_CFLAGS = $(GLIB_HIDDEN_VISIBILITY_CFLAGS)`.
- Source set: `libcharset.h`, `localcharset.h`, `localcharset.c`.
- Build outputs: `charset.alias` from `config.charset`; `ref-add.sed` and `ref-del.sed` from `.sin` templates via `sed`.
- Integration role: packages the charset-alias resolution code used by GLib locale/encoding support without installing a separate public library artifact.
- Dependencies: includes `$(top_srcdir)/glib.mk`; relies on Automake variables, `config.charset`, and shell/sed tooling.
- Risks: generated `charset.alias` is placed under `$(libdir)` semantics even though the library itself is `noinst`; build/test environments rely on override behavior such as `CHARSETALIASDIR` in the C code.
- Study notes: `EXTRA_DIST` shows this directory is maintained as a patched vendor import, not purely original GLib code.

## `sources/pkg-config/glib/glib/libcharset/codeset.m4`
Purpose: Autoconf macro to detect whether `<langinfo.h>` and `nl_langinfo(CODESET)` are available.

- Important symbols: `AC_DEFUN([AM_LANGINFO_CODESET], ...)`, cache variable `am_cv_langinfo_codeset`, define `HAVE_LANGINFO_CODESET`.
- Dependencies: standard Autoconf macros `AC_CACHE_CHECK`, `AC_TRY_LINK`, `AC_DEFINE`.
- Integration role: controls whether `localcharset.c` can use `nl_langinfo(CODESET)` directly or must fall back to environment-based locale parsing.
- Risks: uses older Autoconf style (`AC_TRY_LINK`), so portability depends on the project’s autoconf toolchain tolerating legacy macros.
- Study notes: this macro’s single output flag maps directly to a major compile-time branch in `localcharset.c`.

## `sources/pkg-config/glib/glib/libcharset/glibc21.m4`
Purpose: Autoconf macro to detect GNU libc 2.1 or newer.

- Important symbols: `AC_DEFUN([gl_GLIBC21], ...)`, cache variable `ac_cv_gnu_library_2_1`, substituted output `GLIBC21`.
- Detection method: preprocesses `<features.h>` and checks `__GNU_LIBRARY__`, `__GLIBC__`, and `__GLIBC_MINOR__`.
- Dependencies: `AC_CACHE_CHECK`, `AC_EGREP_CPP`, `AC_SUBST`.
- Integration role: makes glibc-version knowledge available to configure-time logic elsewhere; this file itself only sets the substitution variable.
- Risks: compile-time libc macro probing can be brittle on non-glibc libcs that expose partial compatibility headers.
- Study notes: no direct C source in this prompt consumes `GLIBC21`, so its downstream effect is outside the visible subset.

## `sources/pkg-config/glib/glib/libcharset/libcharset.h`
Purpose: tiny wrapper header around `localcharset.h`, plus relocation-support API declaration.

- Important symbols: includes `localcharset.h`; declares `libcharset_set_relocation_prefix(const char *orig_prefix, const char *curr_prefix)`.
- Dependencies: C/C++ linkage guards only; no GLib-specific types here.
- Integration role: presents the imported GNU libcharset interface boundary; relocation support is declared even though its implementation is not visible in this subset.
- Risks: declared relocation API is only meaningful if `ENABLE_RELOCATABLE` support and implementation exist elsewhere.
- Study notes: this file preserves upstream libcharset naming rather than GLib’s internal `_g_locale_*` naming style.

## `sources/pkg-config/glib/glib/libcharset/localcharset.c`
Purpose: imported/libcharset-based implementation for discovering the current locale charset, canonicalizing aliases, and lazily loading alias mappings.

- Important symbols: global static `charset_aliases`; `_g_locale_get_charset_aliases()`, `_g_locale_charset_raw()`, `_g_locale_charset_unalias()`.
- Alias source handling: on most non-Windows/non-VMS systems it reads `charset.alias` from `CHARSETALIASDIR` or relocated `LIBDIR`, parsing lines into a packed NUL-separated alias/canonical string table. On VMS and Win32/Cygwin it uses compiled-in alias tables instead.
- Charset detection: prefers `nl_langinfo(CODESET)` when `HAVE_LANGINFO_CODESET`; otherwise falls back to locale environment parsing. Windows and OS/2 use codepage APIs and synthesize names like `CP1252`.
- Relocation/config dependencies: branches on `ENABLE_RELOCATABLE`, `LIBDIR`, `HAVE_LANGINFO_CODESET`, `HAVE_DECL_GETC_UNLOCKED`, and multiple platform macros.
- Integration role: underpins higher-level locale/charset discovery in GLib by converting platform-specific encodings and aliases into canonical names.
- Risks: lazy initialization of `charset_aliases` is intentionally only partially synchronized via `volatile`; comments admit this is a best-effort defense, not robust threading. File parsing uses incremental `malloc`/`realloc` and small fixed scan buffers (`%50s`), so malformed or long alias entries are truncated/ignored rather than fully handled.
- Study notes: `_g_locale_charset_unalias()` never returns empty string, forcing `"ASCII"` as a last resort to avoid recursive “locale encoding” resolution in GNU libiconv.

## `sources/pkg-config/glib/glib/libcharset/localcharset.h`
Purpose: declares the internal charset-detection helpers implemented in `localcharset.c`.

- Important symbols: `_g_locale_charset_raw()`, `_g_locale_charset_unalias()`, `_g_locale_get_charset_aliases()`.
- Dependencies: none beyond standard C/C++ linkage guards.
- Integration role: narrow internal interface for higher-level GLib locale code or the vendored libcharset wrapper to query raw and canonicalized charset names.
- Risks: all returned strings are documented as static/non-owned; callers must not free them and must understand that alias storage may point into process-global cached data.
- Study notes: the underscore-prefixed API names make this header look internal even though it is shipped inside the vendored subcomponent.

## `sources/pkg-config/glib/glib/libcharset/make-patch.sh`
Purpose: helper script to regenerate `libcharset-glib.patch` against an external upstream libcharset source tree.

- Important steps: validates one argument and presence of `$ORIGINAL/lib/localcharset.c`; extracts `VERSION` from `configure.ac`; diffs selected upstream files against the local vendored copies and appends unified diffs into `libcharset-glib.patch`.
- Dependencies: `sh`, `grep`, `sed`, `diff`.
- Integration role: documents/automates the maintenance workflow for keeping GLib’s vendored libcharset modifications reviewable as a patch on top of upstream.
- Risks: unquoted shell variables/paths will break on spaces or shell metacharacters; `VERSION` extraction assumes a simple `VERSION=` line shape.
- Study notes: only a curated subset of files is diffed, which implies local changes outside that subset would not be represented in the generated patch.

## `sources/pkg-config/glib/glib/libcharset/update.sh`
Purpose: helper script to refresh the vendored libcharset files from an upstream checkout, then reapply GLib’s patch.

- Important steps: validates the upstream path; copies selected source, header-template, and m4 files into the local tree; applies `libcharset-glib.patch`; writes a provenance note to `../../aclibcharset.m4`.
- Dependencies: `sh`, `grep`, `sed`, `cp`, `patch`.
- Integration role: complements `make-patch.sh` as the “vendor import update” workflow for this subtree.
- Risks: unquoted variables again make path handling fragile; patch application assumes local tree and patch are in sync; copied headers come from `.in` files upstream but are renamed directly to `.h`, so configure-substitution expectations must already match GLib’s patching model.
- Study notes: the final `aclibcharset.m4` write is only a provenance banner in this visible snippet; any real macro content must come from elsewhere.
