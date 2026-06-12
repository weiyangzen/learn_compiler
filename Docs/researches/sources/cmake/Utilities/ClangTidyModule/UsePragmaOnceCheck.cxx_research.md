# Research: sources/cmake/Utilities/ClangTidyModule/UsePragmaOnceCheck.cxx

## Purpose
- This implementation file provides executable behavior for the local test or utility scenario in `sources/cmake/Utilities/ClangTidyModule/UsePragmaOnceCheck.cxx`.

## Important APIs/Data Structures
- Defined or prominently referenced routines include `cleanPath()`, `DirectiveCache()`, `while()`, `if()`, `createRangeForIfndef()`, `createRangeForDefine()`, `createRangeForEndif()`, `findPreviousHashFromFront()`, `findPreviousHashFromBack()`, `UsePragmaOncePPCallbacks()`, `FileChanged()`, `Ifndef()`.
- Important types or scopes present in the file include `clang`, `tidy`, `cmake`, `is`, `DirectiveCache`, `UsePragmaOncePPCallbacks`, `void`.

## Control Flow
- Execution is straightforward and local: construct objects, call a small set of helper routines, and expose just enough behavior for the surrounding test.

## Dependencies
- Direct include dependencies are `UsePragmaOnceCheck.h`, `algorithm`, `cassert`, `clang/Frontend/CompilerInstance.h`, `clang/Lex/PPCallbacks.h`, `clang/Lex/Preprocessor.h`, `clang/Tooling/Tooling.h`, `llvm/Support/Path.h`.
- The implementation depends on Clang AST matcher and clang-tidy extension APIs to hook into analysis passes.

## Integration Points
- The file directly references other listed artifacts such as `UsePragmaOnceCheck.h`.

## Risks
- Matcher-based diagnostics can overmatch or undermatch if AST shapes vary across language versions or if the check assumes one canonical coding style.

## Test/Build Signals
- The paired `Tests` inputs and expected stdout files are the direct regression signals for this analysis logic.
