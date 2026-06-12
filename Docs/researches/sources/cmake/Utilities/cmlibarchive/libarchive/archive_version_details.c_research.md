# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_version_details.c

## Purpose
This file builds human-readable version strings describing libarchive itself and the optional third-party libraries compiled into the current build. It gives diagnostics, support tooling, and tests a single place to query feature/backend provenance.

## Important APIs/Data Structures
- `archive_version_details(void)` assembles and caches the master version-details string.
- Helper appenders: `archive_regex_version`, `archive_xml_version`, `archive_libb2_version`, `archive_crypto_version`.
- Library-specific getters such as `archive_zlib_version`, `archive_liblzma_version`, `archive_bzlib_version`, `archive_liblz4_version`, `archive_libzstd_version`, `archive_liblzo2_version`, `archive_libbsdxml_version`, `archive_libxml2_version`, `archive_libexpat_version`, `archive_mbedtls_version`, `archive_nettle_version`, `archive_openssl_version`, `archive_libmd_version`, `archive_commoncrypto_version`, `archive_cng_version`, `archive_wincrypt_version`, `archive_librichacl_version`, `archive_libacl_version`, `archive_libattr_version`, `archive_libiconv_version`, `archive_libpcre_version`, and `archive_libpcre2_version`.
- Uses a static `struct archive_string str` plus `init` flag as a process-lifetime cache.

## Control Flow
Most helpers are compile-time feature probes wrapped around tiny runtime formatters. `archive_version_details` lazily initializes a static string once, appending libarchive’s own version and then selectively concatenating backend names/versions when their getter returns non-`NULL`. Individual getters either return compile-time literals, query library runtime version functions, or synthesize strings into static buffers when older APIs expose only numeric macros. The crypto/XML/regex helpers consolidate multi-backend selection so the main builder stays linear.

## Dependencies
- Includes numerous optional third-party headers behind `HAVE_*` and `ARCHIVE_CRYPTOR_USE_*` macros.
- Uses `archive_string.h` string builders and private crypto/digest headers for backend feature selection.
- Relies on platform crypto APIs such as WinCrypt when enabled.

## Integration Points
- External or test code can call `archive_version_details()` to report the exact libarchive build composition.
- Build/test diagnostics often compare or print these strings to confirm optional dependencies were linked correctly.
- The per-library getters provide narrower integration points for tests or compatibility shims that need a single backend’s version.

## Risks
- The cached static string is not synchronized, so concurrent first-call initialization is only as safe as the broader library’s expectations for unsynchronized static initialization.
- The file is compile-configuration heavy; mismatched feature macros and headers can easily cause stale or misleading version reporting.
- `archive_version_details` assigns `libattr` from `archive_libacl_version()` instead of `archive_libattr_version()`, which looks like a real integration bug and could misreport libattr details.
- Several getters return pointers to static writable buffers, so callers must treat returned strings as borrowed and non-thread-isolated.

## Test/Build Signals
- The sheer number of `#if` branches makes matrix builds across dependency combinations important.
- Version getters for older library releases contain numeric fallback formatting paths; those should be covered when compatibility with older dependency versions matters.
- The apparent `libattr`/`libacl` mismatch is a concrete signal for targeted regression coverage.
