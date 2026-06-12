# Research: sources/cmake/Source/cmGeneratorTarget_Options.cxx

## Purpose

This file computes compile options, compile features, compile definitions, precompile headers, link options, static-library archiver options, and link dependencies for a generator target. It is also responsible for wrapping abstract `LINKER:` and `ARCHIVER:` option syntax into toolchain-specific driver flags.

## Important APIs And Data Structures

- `GetCompileOptions`, `GetCompileFeatures`, `GetCompileDefinitions`, `GetPrecompileHeaders`, `GetLinkOptions`, `GetStaticLibraryLinkOptions`, `GetLinkDepends`.
- `ResolveLinkerWrapper`, `ResolveArchiverWrapper`, and `ResolvePrefixWrapper`: translate abstract wrapper syntax into compiler/archiver-specific flags.
- `processOptions`: shared deduplicate/parse/log helper, including `SHELL:` support and device-link delimiters.
- `wrapOptions`: lower-level wrapper expansion helper with normalization rules for nested linker flags.
- `MsvcCharSetInfo` and `GetMsvcCharSet`: detect or inject `_UNICODE`, `_MBCS`, or `_SBCS` compile definitions under CMP0204.

## Control Flow

Each getter follows the same pattern: check a per-config/language cache where applicable, create a generator-expression context plus DAG checker, evaluate the corresponding property entries, add transitive `INTERFACE_*` entries, and run `processOptions` to deduplicate and preserve backtraces. Compile features intentionally skip caching because they are just flattened from current entries.

Link-option handling is more involved. Device-link mode can suppress propagation under old CMP0105 behavior, preserve `<DEVICE_LINK>` blocks, wrap host-only options in device compiler wrapper flags, and finally normalize `LINKER:` prefixed items into actual driver syntax. Static-library options similarly resolve `ARCHIVER:` wrappers. Link-dependency collection reads local `LINK_DEPENDS` plus transitive `INTERFACE_LINK_DEPENDS`.

## Dependencies

The file relies on `cmEvaluatedTargetProperty`, `cmGenExContext`, `cmGeneratorExpressionDAGChecker`, `cmList`, `cmRange`, `cmSystemTools`, `cmPolicies`, and `cmake` definitions such as `CMAKE_<LANG>_*_WRAPPER_FLAG` and `_WRAPPER_FLAG_SEP`.

## Integration Points

- Consumes property-entry vectors stored on `cmGeneratorTarget`.
- Feeds compiler and linker rule generation elsewhere in the generator layer.
- Interacts with device-link state, interface propagation rules, and policy gates CMP0099, CMP0105, and CMP0204.

## Risks

- Wrapper-flag expansion is highly toolchain-sensitive; incorrect parsing would silently corrupt command lines.
- `SHELL:` handling and nested linker normalization can change quoting or token boundaries.
- Automatic MSVC charset definition injection is policy-gated and language-dependent, making it easy to regress on Windows-family toolchains.

## Test/Build Signals

- Debug logging can be enabled for `COMPILE_OPTIONS`, `COMPILE_FEATURES`, `COMPILE_DEFINITIONS`, `LINK_OPTIONS`, and `PRECOMPILE_HEADERS`.
- Good regression cases include `LINKER:` and `ARCHIVER:` expansion, device-link delimiter handling, `SHELL:` tokenization, interface propagation, and MSVC charset defaults under CMP0204.
- Cache separation by config, language, and device-link mode is externally observable through repeated generation on multi-config projects.
