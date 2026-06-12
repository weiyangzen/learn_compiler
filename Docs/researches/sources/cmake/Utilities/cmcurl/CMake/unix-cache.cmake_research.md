# Research: sources/cmake/Utilities/cmcurl/CMake/unix-cache.cmake

## Purpose
This module pre-fills many curl feature-detection results for Unix-like platforms so configure can skip repeated probing work. It acts as a curated platform capability table keyed by OS family rather than by live compile/run tests.

## Important APIs/data structures
- Large set of `HAVE_*` cache-style variables such as `HAVE_ACCEPT4`, `HAVE_EVENTFD`, `HAVE_GETADDRINFO_THREADSAFE`, `HAVE_STDATOMIC_H`, and `USE_UNIX_SOCKETS`.
- Platform predicates: `APPLE`, `CYGWIN`, `ANDROID`, `BSD`, `_CURL_OLD_LINUX`, and `CMAKE_SYSTEM_NAME`.
- Boolean/value assignments for header presence, function availability, struct members, and runtime behavior assumptions.

## Control flow
The script first enforces that it is only included on `UNIX` platforms. It then proceeds as a linear sequence of conditional assignments, setting feature variables according to platform family, specific OS names, and a few secondary qualifiers such as Android API level or `_CURL_OLD_LINUX`.

Most branches follow an allow/deny pattern: certain OSes explicitly disable an API while Linux and selected BSDs enable it. The file ends by setting broad standard-library assumptions and `USE_UNIX_SOCKETS`, completing the prefilled feature set consumed by the rest of curl's configuration logic.

## Dependencies
- Included only when `_CURL_PREFILL` is enabled and the current platform is Unix-like.
- Relies on CMake-provided platform variables such as `UNIX`, `APPLE`, `CYGWIN`, `ANDROID`, `ANDROID_PLATFORM_LEVEL`, `BSD`, `CMAKE_SYSTEM_NAME`, and `_CURL_OLD_LINUX`.
- Its assignments are meaningful only because later configure code and generated headers expect the `HAVE_*` convention.

## Integration points
- Loaded from [sources/cmake/Utilities/cmcurl/CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMakeLists.txt:810) inside the `_CURL_PREFILL` branch.
- Complements the feature-test macros from `Macros.cmake` by supplying known answers before slower `check_*` probes run.
- The top of [CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMakeLists.txt:1) forces `_CURL_PREFILL` on only for `WIN32`, but the later option still allows Unix prefilling when explicitly enabled.

## Risks
- The file encodes platform knowledge manually, so new libc or kernel changes can invalidate assumptions without any compile-time probe catching the drift.
- Some entries are intentionally approximate, for example comments noting C-library dependence or old/new Linux behavior, which means unusual distributions can diverge from these defaults.
- Because values are prefilled rather than discovered, a wrong assignment can silently alter generated configuration headers and code paths.
- The module covers many Unix variants but not exhaustively; unsupported or newly added systems may fall through without values for some expected symbols.

## Test/build signals
- The module fails immediately with `FATAL_ERROR` when included on a non-Unix platform.
- Successful configure with `_CURL_PREFILL` enabled avoids many active checks, so the main signal is faster configuration rather than explicit probe logs.
- Comments such as the `_CURL_OLD_LINUX` branch and Android API-level gate document where the maintainers already regard the prefill values as sensitive.
