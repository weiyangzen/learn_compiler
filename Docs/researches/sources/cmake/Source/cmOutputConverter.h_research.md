# Research: sources/cmake/Source/cmOutputConverter.h

- Purpose: Declares the path and shell-escaping facade used by generators to turn CMake-internal strings into build-tool-safe output paths, command arguments, and language-format enums.
- Important APIs/data structures: `cmOutputConverter` stores a `cmStateSnapshot`, top-level source/binary roots, `TopRelation`, and a `LinkScriptShell` flag; public APIs include `MaybeRelativeTo*`, `ConvertToOutputFormat`, `ConvertToOutputForExisting`, `EscapeForShell`, `EscapeForCMake`, `EscapeWindowsShellArgument`, `GetFortranFormat`, and `GetFortranPreprocess`.
- Control flow: Callers construct the converter from snapshot state, optionally override `MaybeRelativeToWorkDir`, then route strings through format-specific conversion and private helpers such as `Shell_ArgumentNeedsQuotes`, `Shell_SkipMakeVariables`, and `MaybeRelativeTo`.
- Dependencies: Depends on `cmStateSnapshot`, forward-declared `cmState`, and `cm::string_view`; the implementation side is expected to query state for platform/generator behavior.
- Integration points: Used by generator code, custom command emission, response-file generation, and any component that needs consistent source/binary relative path rewriting or shell quoting.
- Risks: Behavior is policy- and platform-sensitive; incorrect flag combinations can under-escape arguments, mis-handle make variables, or compute unsafe relative paths when source and binary trees overlap.
- Test/build signals: The header exposes multiple output modes (`SHELL`, `NINJAMULTI`, `RESPONSE`) and Windows-specific quoting hooks, which implies cross-generator and cross-platform tests are the key validation signals.
