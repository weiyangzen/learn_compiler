# Research: sources/cmake/Source/cmInstallDirs.h

## Purpose
Declares the namespace-level helpers that return default installation directory paths.

## Important APIs/Data Structures
- Namespace `cm::InstallDirs` exports `Get*Directory` helpers for standard install destinations.
- `GetDirectoryForType(cmMakefile const*, cm::string_view type)` is the generic type-to-directory lookup.

## Control Flow
The header describes a pure functional helper surface: callers provide a `cmMakefile`, and the implementation resolves configured or fallback directory names.

## Dependencies
Depends on `cm::string_view`, `std::string`, and a forward declaration of `cmMakefile`.

## Integration Points
Shared utility for install command parsing and generator setup whenever default destinations are needed.

## Risks
Because these helpers centralize defaults, even small API or semantic changes can shift install layouts for many subcommands.

## Test/Build Signals
Compile-time signal is small. Runtime checks should verify type mapping and override-variable resolution.
