# Research: sources/gcc/libcody/resolver.cc

## Purpose
`sources/gcc/libcody/resolver.cc` provides the default implementation of libcody’s module-resolution policy. It maps module or header names to cache filenames, answers protocol requests about repository paths and compiled modules, and optionally translates include paths to cached CMI artifacts.

## Important APIs/Data Structures
- `Cody::Resolver` is the central abstraction; this file implements its default virtual behavior.
- Path-shaping helpers include `IsDirSep`, `IsAbsPath`, `DIR_SEPARATOR`, `DOT_REPLACE`, `COLON_REPLACE`, and `REPO_DIR`.
- Key methods are `GetCMISuffix()`, `GetCMIName(...)`, `ConnectRequest(...)`, `ModuleRepoRequest(...)`, `ModuleExportRequest(...)`, `ModuleImportRequest(...)`, `ModuleCompiledRequest(...)`, `IncludeTranslateRequest(...)`, and `ErrorResponse(...)`.
- `struct stat` and optionally `fstatat` are used to probe whether translated CMI files exist beneath the repository directory.

## Control Flow
- Platform-local helpers normalize directory-separator and absolute-path logic differently for Windows and non-Windows hosts.
- `GetCMISuffix()` returns the fixed suffix `"cmi"`, while `GetCMIName()` transforms an input module/header name into a cache filename:
  it marks absolute header paths with a leading `.`, rewrites leading `./` and embedded `../` segments to commas, replaces module-name `:` with `-`, and appends `.cmi`.
- `ConnectRequest()` enforces protocol version compatibility: newer client versions trigger `ErrorResponse("version mismatch")`, otherwise the server receives `ConnectResponse("default")` and the current resolver instance remains active.
- `ModuleRepoRequest()` returns the repository directory name `cmi.cache`.
- Deprecated export/import requests both map the requested module through `GetCMIName()` and answer with `PathnameResponse`.
- `ModuleCompiledRequest()` always returns `OK`, while `IncludeTranslateRequest()` checks whether the derived cache file exists under `cmi.cache`; it returns a translated pathname on success or `BOOL FALSE` otherwise.
- `WaitUntilReady()` and the destructor are empty default hooks, and `ErrorResponse()` forwards message delivery to the `Server`.

## Dependencies
- Includes `internal.hh` for the `Resolver`/`Server` declarations and supporting types.
- Uses POSIX file APIs `open`, `close`, `stat`, and conditionally `fstatat`, along with `<sys/stat.h>` and `<fcntl.h>`.
- Compile-time file-probe behavior is selected by the local `HAVE_FSTATAT` preprocessor heuristic rather than a configure-generated test.

## Integration Points
- This file defines the default server-side behavior invoked by request dispatch in `server.cc`.
- Cache naming produced by `GetCMIName()` is the bridge between protocol-level module names and on-disk CMI layout under `cmi.cache`.
- `IncludeTranslateRequest()` integrates compile-time include lookup with runtime filesystem state, making repository contents part of protocol behavior.
- `ConnectRequest()` is the protocol handshake gate tying resolver selection to protocol version negotiation.

## Risks
- `GetCMIName()` encodes path normalization policy directly in string rewriting logic; any mismatch with the compiler’s expectations would break cache lookup.
- The local `HAVE_FSTATAT` heuristic is platform- and macro-sensitive and may drift from actual libc or OS capabilities.
- `IncludeTranslateRequest()` only checks file existence and regular-file status, not readability beyond the comment’s noted limitation.
- The default resolver returns success for `ModuleCompiledRequest()` unconditionally, which may be too optimistic if callers assume it reflects real compilation state.

## Test/Build Signals
- Good tests should cover module-name rewriting, absolute and relative header path mapping, colon replacement, and `../` normalization behavior.
- Handshake tests should verify accepted protocol versions versus `"version mismatch"` errors for newer peers.
- Filesystem-based tests around `IncludeTranslateRequest()` are important, especially on systems with and without `fstatat`.
- Build portability signals center on the file API selection logic and on consistent behavior across Unix and Windows path conventions.
