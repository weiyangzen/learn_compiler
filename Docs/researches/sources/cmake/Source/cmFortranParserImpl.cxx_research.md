# Research: sources/cmake/Source/cmFortranParserImpl.cxx

## Purpose
Implements the runtime behavior for the Fortran dependency parser declared in `cmFortranParser.h`, including include-file stacking, token buffering, module/submodule bookkeeping, and limited preprocessing semantics.

## Important APIs/Data Structures
- `cmFortranParser_s` constructor/destructor initialize and destroy the flex scanner.
- `FindIncludeFile`, `ModName`, and `SModName` implement file and module naming logic.
- File-stack functions `cmFortranParser_FilePush`, `FilePop`, and `Input` coordinate nested source consumption.
- Semantic rule callbacks mutate `cmFortranSourceInfo`, `PPDefinitions`, `InInterface`, `InPPFalseBranch`, and `SkipToEnd`.

## Control Flow
- Construction initializes scanner state and installs a dummy buffer so the lexer always has a fallback buffer when file nesting unwinds.
- Include handling first checks absolute paths, then the including file's directory, then configured include paths; successful includes are recorded and pushed immediately for inline parsing.
- The input callback reads from the top-of-stack file and injects a trailing newline if the file ended without one so parsing still sees a statement terminator.
- Semantic callbacks normalize module names to lowercase and record `.mod`/submodule outputs or requirements while skipping work inside false preprocessor branches.
- Preprocessor support is branch-stack based: `ifdef`/`ifndef` can suppress inactive branches accurately enough for macro presence, while generic `if`/`elif` intentionally treat branches conservatively because expression parsing is incomplete.

## Dependencies
- Uses `cmSystemTools` and `cmStringAlgorithms` for path normalization and naming.
- Depends on generated scanner APIs from `cmFortranLexer.h` and parser declarations from `cmFortranParser.h`.
- Uses stdio, stacks, sets, and vectors for file and preprocessor state.

## Integration Points
- Supplies the semantic engine for CMake's Fortran dependency scanning.
- Feeds `cmFortranSourceInfo` objects consumed by higher-level dependency-generation code.
- Interacts with compiler-specific submodule naming via `cmFortranCompiler::SModSep` and `SModExt`.

## Risks
- Include recursion suppression relies on `VisitedFilePaths`; if paths are not normalized consistently, duplicate parses or missed includes are possible.
- The documented `#if`/`#elif` limitation means conditional dependencies can be over-approximated.
- Scanner buffer and FILE* stack management must remain balanced to avoid leaks or use-after-free bugs.

## Test/Build Signals
- Good tests cover nested includes, duplicate include suppression, interface blocks, submodule naming, line directives, and macro-controlled branches.
- Build sensitivity centers on compatibility with generated lexer/parser code and C stdio behavior across platforms.
