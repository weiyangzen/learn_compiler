## `sources/pkg-config/glib/glib/win_iconv.c`
- Purpose: Windows `iconv` implementation that first tries a dynamically loaded libiconv-compatible DLL and otherwise falls back to an internal converter built on Win32 APIs (`MultiByteToWideChar`, `WideCharToMultiByte`, optionally `mlang.dll`).
- Important symbols: exported `iconv_open()`, `iconv_close()`, `iconv()`; internal state structs `csconv_t` and `rec_iconv_t`; per-encoding handlers like `kernel_mbtowc`, `mlang_wctomb`, `utf16_*`, `utf32_*`, `iso2022jp_*`; huge `codepage_alias[]` lookup table; compatibility remap tables for CP932/EUC-JP/ISO-2022-JP.
- Configuration paths: `DEFAULT_LIBICONV_DLL`, optional `USE_LIBICONV_DLL`, `MAKE_DLL`, `MAKE_EXE`; runtime env `WINICONV_LIBICONV_DLL` accepts a comma-separated DLL list; `GLIB_COMPILATION` changes default UTF-16/32 endianness aliases.
- Dependencies: Win32 headers/APIs, CRT `_errno`, optional `mlang.dll`, optional imported libiconv DLL exposing either `iconv_*` or `libiconv_*`.
- Integration role: acts as compatibility glue for GLib/pkg-config builds on Windows where native iconv is absent or inconsistent; includes a standalone test CLI under `MAKE_EXE`.
- Risks/study notes: comments explicitly warn conversion is not strict enough for validation; several codepages have hand-written length/state logic; BOM handling mutates source codepage state mid-stream; libiconv DLL probing relies on PE import table walking and 32-bit-style casts (`DWORD`/module-base arithmetic), which is portability-sensitive.

## `sources/pkg-config/glib/m4macros/Makefile.am`
- Purpose: Automake fragment installing GLib’s public M4 macros.
- Important symbols/config: `installed_m4 = glib-2.0.m4 glib-gettext.m4 gsettings.m4`; `m4datadir = $(datadir)/aclocal`; `EXTRA_DIST` and `noinst_DATA` are extended with the same macro files.
- Dependencies: includes `$(top_srcdir)/glib.mk`; assumes Automake variable conventions.
- Integration role: ensures these macro sources are distributed and installed where `aclocal` can find them.
- Risks/study notes: only the three listed macros are installed; `attributes.m4`/`glibtests.m4` are not listed here, so they appear to be internal-support macros unless installed elsewhere.

## `sources/pkg-config/glib/m4macros/attributes.m4`
- Purpose: Autoconf macro library for probing compiler/linker feature support, especially GCC-style `__attribute__`s and warning/linker flags.
- Important symbols: `CC_CHECK_FLAG_APPEND`, `CC_CHECK_FLAGS_APPEND`, `CC_CHECK_LDFLAGS`, `CC_NOUNDEFINED`, `CC_CHECK_WERROR`, `CC_CHECK_ATTRIBUTE`, and per-feature wrappers like `CC_ATTRIBUTE_CONSTRUCTOR`, `CC_ATTRIBUTE_VISIBILITY`, `CC_FUNC_EXPECT`, `CC_ATTRIBUTE_ALIGNED`.
- Dependencies: standard Autoconf primitives (`AC_CACHE_CHECK`, `AC_COMPILE_IFELSE`, `AC_LINK_IFELSE`, `AC_DEFINE`, `AC_SUBST`); also references `CC_CHECK_CFLAGS_SILENT`, which must come from some other macro source.
- Integration role: configure-time capability detection that can define `SUPPORT_ATTRIBUTE_*`, `SUPPORT_FLAG_VISIBILITY`, `SUPPORT__BUILTIN_EXPECT`, and `ATTRIBUTE_ALIGNED_MAX` for downstream C compilation.
- Risks/study notes: many checks enforce `-Werror`/equivalent so ignored attributes fail detection cleanly; `CC_NOUNDEFINED` uses host pattern exclusions for BSD variants because shared-object no-undefined behavior differs there.

## `sources/pkg-config/glib/m4macros/glib-2.0.m4`
- Purpose: legacy `AM_PATH_GLIB_2_0` macro for locating GLib and related modules via `pkg-config`, plus optional compile/run validation.
- Important symbols/config: `AM_PATH_GLIB_2_0([MINIMUM-VERSION], ...)`; builds `pkg_config_args` from requested modules (`gmodule`, `gobject`, `gthread`, `gio*`); exports `GLIB_CFLAGS`, `GLIB_LIBS`, `GLIB_GENMARSHAL`, `GOBJECT_QUERY`, `GLIB_MKENUMS`, `GLIB_COMPILE_RESOURCES`.
- Dependencies: `PKG_PROG_PKG_CONFIG([0.16])`, shell `sed`, compile/link/run tests against `<glib.h>`.
- Integration role: configure-time compatibility shim for consumers not using modern `PKG_CHECK_MODULES`.
- Risks/study notes: contains `AC_TRY_RUN`/`AC_TRY_LINK`, so behavior changes under cross-compilation; performs runtime version sanity checks between headers, pkg-config metadata, and linked library, which is stronger but more fragile than pure metadata checks.

## `sources/pkg-config/glib/m4macros/glib-gettext.m4`
- Purpose: GLib-specific gettext/NLS Autoconf macro bundle, intentionally avoiding bundled libintl and preferring system gettext support.
- Important symbols: private wrappers `glib_DEFUN`/`glib_REQUIRE`; main macros `GLIB_LC_MESSAGES`, `GLIB_PATH_PROG_WITH_TEST`, `GLIB_WITH_NLS`, `GLIB_GNU_GETTEXT`, `GLIB_DEFINE_LOCALEDIR`, `GLIB_RUN_PROG`; public aliases `AM_GLIB_GNU_GETTEXT`, `AM_GLIB_DEFINE_LOCALEDIR`.
- Dependencies: Autoconf, `libintl.h`, libc/libintl symbol probes (`dgettext`, `ngettext`, `bind_textdomain_codeset`), tools `msgfmt`, `gmsgfmt`, `xgettext`, and `po/POTFILES.in`.
- Integration role: drives configure-time NLS detection, catalog tool discovery, `po/Makefile` generation, and locale-dir preprocessor defines.
- Risks/study notes: macro file is old-style and imperative, with many `AC_TRY_*` constructs and direct file generation; it mutates `po/POTFILES` during configure; behavior depends on host-specific libc vs `-lintl` layout.

## `sources/pkg-config/glib/m4macros/glibtests.m4`
- Purpose: small Autoconf helper for test-installation/build toggles.
- Important symbols/config: `GLIB_TESTS`; `--enable-installed-tests` sets `ENABLE_INSTALLED_TESTS`; `--enable-always-build-tests` sets `ENABLE_ALWAYS_BUILD_TESTS`; optional substitutions `installed_test_metadir` and `installed_testdir`.
- Dependencies: `AC_ARG_ENABLE`, `AM_CONDITIONAL`, `AC_SUBST`, `AC_PACKAGE_NAME`.
- Integration role: lets a build opt into shipping installed tests and/or always building tests during `make all`.
- Risks/study notes: shell comparison uses `==` rather than `=`, which is accepted by many shells but is less portable in pure POSIX `/bin/sh`.

## `sources/pkg-config/glib/m4macros/gsettings.m4`
- Purpose: Autoconf/Automake macro that wires GSettings schema validation, installation, uninstall, and optional enum XML generation.
- Important symbols: `GLIB_GSETTINGS`; substitution vars `GSETTINGS_DISABLE_SCHEMAS_COMPILE`, `gsettingsschemadir`, `GLIB_COMPILE_SCHEMAS`, `GSETTINGS_RULES`; helper `_GSETTINGS_SUBST`.
- Dependencies: `PKG_PROG_PKG_CONFIG([0.16])`, `glib-compile-schemas`, `glib-mkenums`, Automake variables/rules.
- Integration role: injects reusable Makefile rules for `.gschema.xml` validation and install-time `gschemas.compiled` regeneration, including cross-build fallback to `AC_PATH_PROG`.
- Risks/study notes: install rule suppresses compilation when `DESTDIR` is set or schemas compilation is disabled; generated rule blob is shell-heavy and sensitive to consumer Makefile variable naming (`gsettings_SCHEMAS`, `gsettings_ENUM_NAMESPACE`, `gsettings_ENUM_FILES`).

## `sources/pkg-config/main.c`
- Purpose: main CLI entrypoint for `pkg-config`; parses options, sets global behavior, resolves packages, and prints versions/variables/dependencies/flags.
- Important symbols: global option state such as `pkg_flags`, `want_exists`, `want_list`, `want_static_lib_list`, `want_validate`; callbacks `define_variable_cb()` and `output_opt_cb()`; `process_package_args()`; `options_table[]`; Windows-specific `init_pc_path()`.
- Dependencies: internal modules `pkg.h` and `parse.h`; GLib option parsing/types; environment variables such as `PKG_CONFIG_PATH`, `PKG_CONFIG_LIBDIR`, `PKG_CONFIG_SYSROOT_DIR`, `PKG_CONFIG_TOP_BUILD_DIR`, `PKG_CONFIG_DISABLE_UNINSTALLED`, `PKG_CONFIG_LOG`, `PKG_CONFIG_DEBUG_SPEW`.
- Integration role: orchestrates all repository `pkg-config` core behavior by configuring search dirs, global variables, dependency mode (`Requires`/`Requires.private`/static libs), and final output.
- Risks/study notes: output-mode compatibility is enforced centrally and some incompatible flags are silently downgraded to warnings; `want_static_lib_list` defaults from compile-time `ENABLE_INDIRECT_DEPS`; many behaviors are controlled through mutable globals in `pkg.c`/`parse.c`.

## `sources/pkg-config/parse.c`
- Purpose: parser for `.pc` package files and dependency/version expressions.
- Important symbols: globals `parse_strict`, `define_prefix`, `prefix_variable`, and on Windows `msvc_syntax`; line reader `read_one_line()` handles comments, escaped `#`, and line continuations; variable expansion via `trim_and_sub()`; dependency tokenizer/parser `split_module_list()` and `parse_module_list()`; field parsers for `Requires`, `Libs`, `Cflags`, `Conflicts`, `URL`; top-level `parse_package_file()` and `parse_package_variable()`.
- Dependencies: GLib string/list/hash/shell helpers, `pkg.h`, libc I/O/ctype; uses `verbose_error()` and `package_get_var()` from the pkg layer.
- Integration role: converts raw `.pc` text into populated `Package` objects, normalizing flags into typed `Flag` nodes and dependency requirements into `RequiredVersion` lists.
- Risks/study notes: parser is intentionally strict and exits on many malformed inputs when `parse_strict` is true; variable substitution is recursive only through repeated lookups, not through a graph pass; `define_prefix` rewrites `prefix`-relative variables based on `pcfiledir`, which is convenient but materially changes parsed metadata.

## `sources/pkg-config/parse.h`
- Purpose: public parser interface for the local `pkg-config` implementation.
- Important symbols: `parse_package_file()`, `parse_module_list()`, `parse_package_variable()`.
- Dependencies: includes `pkg.h` for `Package`/GLib types.
- Integration role: boundary between parser implementation and higher-level package resolution code in `main.c`/`pkg.c`.
- Risks/study notes: header is minimal; parser behavior is also controlled by globals declared in `pkg.h` (`parse_strict`, `define_prefix`, etc.), so API surface is broader than the prototypes alone suggest.

## `sources/pkg-config/pkg-config-guide.html`
- Purpose: end-user/developer documentation source explaining `.pc` file structure, dependency semantics, CLI usage, and Autoconf macros.
- Important content: documents `Name`, `Description`, `URL`, `Version`, `Requires`, `Requires.private`, `Conflicts`, `Cflags`, `Libs`, `Libs.private`; explains overlinking/static-link behavior and `PKG_CONFIG_PATH`.
- Dependencies: static XHTML 1.0 Transitional document with inline CSS only.
- Integration role: shipped documentation for the `pkg-config` toolchain and macro ecosystem in this subtree.
- Risks/study notes: references older project URLs and Autoconf idioms; still useful as a design map because it matches concepts implemented in `parse.c`, `pkg.c`, and `pkg.m4.in`.

## `sources/pkg-config/pkg.c`
- Purpose: core package database, search path handling, dependency loading, version/conflict verification, flag merging, variable lookup, and package listing.
- Important symbols: global state `packages`, `globals`, `search_dirs`; behavior toggles `disable_uninstalled`, `ignore_requires`, `ignore_requires_private`, `ignore_private_libs`; package lookup pipeline `package_init()`, `internal_get_package()`, `get_package()`, `get_package_quiet()`; verification routine `verify_package()`; flag flattening via `recursive_fill_list()`, `merge_flag_lists()`, `packages_get_flags()`; variable helpers `define_global_variable()`, `package_get_var()`, `packages_get_var()`.
- Dependencies: `parse.h`, `rpmvercmp.h`, GLib collections, environment variables for system include/library path filtering.
- Integration role: this is the main engine behind `main.c`; it turns parsed package metadata into resolved dependency graphs and output strings.
- Risks/study notes: heavy use of mutable globals makes behavior order-dependent; `internal_get_package()` exits on missing required deps/conflicts instead of propagating errors; duplicate stripping is only consecutive, so correctness depends on prior package ordering; system `-I/-L` elision consults environment and may change observable output significantly.

## `sources/pkg-config/pkg.h`
- Purpose: central data model and API declarations for the local `pkg-config` implementation.
- Important symbols: `FlagType` bitmask (`LIBS_l`, `LIBS_L`, `LIBS_OTHER`, `CFLAGS_I`, `CFLAGS_OTHER`), `ComparisonType`, structs `Flag`, `RequiredVersion`, `Package`; extern globals `disable_uninstalled`, `pcsysrootdir`, `pkg_config_pc_path`, `parse_strict`, `define_prefix`, `prefix_variable`, and Windows `msvc_syntax`.
- Dependencies: GLib base headers.
- Integration role: shared contract between `main.c`, `parse.c`, `pkg.c`, and version-compare code.
- Risks/study notes: `Package` mixes raw parsed fields, resolved dependency links, verification caches, and output-order metadata; several behaviors depend on external mutation of exposed globals rather than explicit function parameters.

## `sources/pkg-config/pkg.m4.in`
- Purpose: upstream-style `pkg-config` Autoconf macro template that becomes installed `pkg.m4`.
- Important symbols: `PKG_PREREQ`, `PKG_PROG_PKG_CONFIG`, `PKG_CHECK_EXISTS`, `_PKG_CONFIG`, `_PKG_SHORT_ERRORS_SUPPORTED`, `PKG_CHECK_MODULES`, `PKG_CHECK_MODULES_STATIC`, `PKG_INSTALLDIR`, `PKG_NOARCH_INSTALLDIR`, `PKG_CHECK_VAR`.
- Dependencies: Autoconf/M4, runtime `pkg-config` executable, standard shell environment variables (`PKG_CONFIG`, `PKG_CONFIG_PATH`, `PKG_CONFIG_LIBDIR`, etc.).
- Integration role: public build-system interface used by external projects to discover modules and import compiler/linker metadata.
- Risks/study notes: `@VERSION@` substitution ties generated macro versioning to the package release; `PKG_CHECK_MODULES_STATIC` works by temporarily appending `--static` to `PKG_CONFIG`, so nested/custom macro use must preserve shell state correctly.

## `sources/pkg-config/rpmvercmp.c`
- Purpose: version comparison routine borrowed from RPM, used to implement pkg-config’s version semantics.
- Important symbols: `rpmvercmp(const char *a, const char *b)`; helper macros `rstreq`, `risalnum`, `risdigit`, `risalpha`.
- Dependencies: GLib `g_alloca`, libc string/ctype, local `rpmvercmp.h`.
- Integration role: backend for `compare_versions()` and all `Requires`/CLI version constraint checks in `pkg.c` and `main.c`.
- Risks/study notes: algorithm compares alphanumeric segments with RPM semantics rather than strict dotted-number parsing; comments note intentional divergence only for C99 avoidance, so behavior is expected to track upstream RPM closely.

## `sources/pkg-config/rpmvercmp.h`
- Purpose: declaration header for the RPM-derived version comparator.
- Important symbols: `int rpmvercmp(const char *a, const char *b);`
- Dependencies: none beyond standard C inclusion by consumers.
- Integration role: thin API boundary used by `pkg.c`.
- Risks/study notes: semantics are nontrivial and live entirely in the implementation/comments; header alone does not document RPM edge cases beyond return convention.

## `sources/sysprof/.gitlab-ci.yml`
- Purpose: GitLab CI pipeline definition for the `sysprof` subtree.
- Important configuration: includes GNOME shared CI templates/components for Flatpak, GNOME OS basic CI, and release service; defines `test` and `deploy` stages; sets Flatpak variables such as `FLATPAK_MODULE`, `MANIFEST_PATH`, `RUNTIME_REPO`, `APP_ID`, `BUNDLE`.
- Dependencies: external GitLab CI includes from `gnome/citemplates` and `gitlab.gnome.org/GNOME/citemplates`; Flatpak manifests/tooling not shown here.
- Integration role: drives test builds, Flatpak artifact generation for `x86_64`/`aarch64`, and nightly publication jobs.
- Risks/study notes: uses `@master` template references, which are moving targets; much CI behavior is delegated to included components, so local visibility into exact job scripts is limited.

## `sources/sysprof/contrib/eggbitset/eggbitset.c`
- Purpose: implementation of `EggBitset`, a boxed GLib-friendly bitset abstraction backed by roaring bitmaps.
- Important symbols: boxed type `EggBitset`; refcounted struct holding `roaring_bitmap_t`; API for membership, size/min/max/nth queries, range/rectangle add-remove, set operations (`union`, `intersect`, `subtract`, `difference`), shifts/splice, and iterator boxed type `EggBitsetIter`.
- Dependencies: `glib-object`, local `eggbitset.h`, and direct inclusion of `roaring.c` as the bitmap engine.
- Integration role: reusable low-level collection for Sysprof/GTK-style selection models; Meson builds it as a static helper library.
- Risks/study notes: direct inclusion of `roaring.c` means implementation is compiled into this TU rather than linked separately; some operations (`shift_left/right`, `splice`) copy and rebuild sets, so they are correctness-oriented rather than cheap in-place transforms; API carefully guards integer overflow for range operations.

## `sources/sysprof/contrib/eggbitset/eggbitset.h`
- Purpose: public header for the `EggBitset` API and iterator ABI surface.
- Important symbols: boxed type macros and declarations, autoptr cleanup, full set/query/mutation API, opaque stack-allocated `EggBitsetIter` with fixed `gpointer private_data[10]`, iterator init/move/access functions.
- Dependencies: `glib-object.h`.
- Integration role: stable consumer-facing contract for code using the helper library; the iterator storage size is ABI-relevant because callers allocate it by value.
- Risks/study notes: `EggBitsetIter` size must remain large enough for `roaring_uint32_iterator_t`; implementation enforces that with `G_STATIC_ASSERT`, so header/layout coupling is deliberate and important.

## `sources/sysprof/contrib/eggbitset/meson.build`
- Purpose: Meson build definition for the `eggbitset` helper library.
- Important configuration: compiles `eggbitset.c` into static library `eggbitset`; sets `gnu_symbol_visibility: 'hidden'`; publishes `libeggbitset_static_dep` with local include dir and link target.
- Dependencies: `gio_dep` from the parent Meson environment.
- Integration role: exposes `eggbitset` as an internal static dependency other Sysprof targets can consume.
- Risks/study notes: only a static library is built here, so symbol visibility mostly affects internal linkage hygiene rather than installed shared-library ABI; source list is intentionally tiny because roaring implementation is included from `eggbitset.c`.
