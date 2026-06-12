# Research: sources/cmake/Utilities/cmcurl/lib/version.c

## Purpose
This file builds libcurl's runtime version-reporting surface. It assembles the human-readable `curl_version()` string, initializes and returns the structured `curl_version_info_data`, enumerates supported protocols, and derives feature names and bitmasks from the current build and limited runtime checks.

## Important APIs and Data Structures
- `curl_version`: returns a static string containing `libcurl/<version>` plus enabled dependency versions.
- `curl_version_info`: populates and returns a static `curl_version_info_data` structure.
- Helper formatters:
  - `brotli_version`
  - `zstd_version`
  - `psl_version`
  - `idn_version`
- Feature-presence helpers:
  - `idn_present`
  - `https_proxy_present`
  - `ech_present`
- Static data:
  - `supported_protocols[]` is the exported NULL-terminated protocol list.
  - `features_table[]` maps human-readable feature names to optional runtime predicates plus legacy bitmask flags.
  - `feature_names[]` is filled at runtime from `features_table`.
  - `version_info` is the process-global `curl_version_info_data` instance updated in place.

## Control Flow
`curl_version` builds a stable string in a static buffer. It optionally honors the `CURL_VERSION` environment variable in debug builds, then concatenates the base libcurl version with enabled library/version fragments such as SSL, zlib, brotli, zstd, c-ares, IDN, PSL, SSH, HTTP2, HTTP3, GSASL, GSSAPI, and LDAP. The code is careful to append only while space remains and to avoid temporary inconsistent states in the static buffer.

`curl_version_info` populates individual fields of the static `version_info` structure from compile-time enabled libraries and runtime probes. It then iterates `features_table`, calling any predicate functions, OR-ing feature bits into `version_info.features`, and filling the `feature_names` array with the names that are actually present. Legacy compatibility adds `CURL_VERSION_CURLDEBUG` in debug builds.

## Dependencies
- Core curl internals: `urldata.h`, `vtls/vtls.h`, `http2.h`, `vssh/ssh.h`, `vquic/vquic.h`, and `easy_lock.h`.
- Optional third-party libraries: nghttp2, c-ares, libidn2, libpsl, zlib, brotli, zstd, gsasl, LDAP support.
- Feature-specific helpers from elsewhere in libcurl such as `Curl_ssl_version`, `Curl_ssl_supports`, `Curl_http2_ver`, `Curl_quic_ver`, `Curl_ssh_version`, and `Curl_ldap_version`.

## Integration Points
- Public libcurl callers consume `curl_version()` and `curl_version_info()` directly.
- Auth-related build features from the listed `vauth` sources are surfaced here as feature names and bit flags: `gsasl`, `GSS-API`, `Kerberos`, `NTLM`, `SPNEGO`, `SSPI`.
- Protocol support lists and feature arrays generated here inform user-space capability checks, diagnostics, and compatibility gating.

## Risks
- The static global buffers make thread-safety depend on the invariant that repeated calls compute the same values; the comment explicitly calls this out.
- `version_info` is mutated on each call to `curl_version_info`, so callers should not assume immutable storage across library configuration changes or unusual initialization order.
- The feature list mixes pure compile-time flags with runtime predicates, so incorrect runtime probes could cause mismatches between actual and reported capability.
- Adding new features requires keeping both the table ordering and documentation alignment correct; the `FEATURE()` macro comment signals that this file is part of a larger documentation contract.

## Test and Build Signals
- The file is a build-configuration crossroads, with many `#ifdef` branches that reflect optional dependencies.
- There is an explicit compile-time guard that errors if ECH is enabled without HTTPSRR support.
- Debug builds can override the version string via environment variable, which is useful for tests.
- The auth-related features reported here provide a runtime cross-check that the corresponding `vauth` backends were compiled in.
