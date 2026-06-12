# Research: sources/cmake/Source/cmFortranParser.h

## Purpose
Declares the hand-written support layer around the generated Fortran lexer/parser used to scan source files for module provides/requires, includes, intrinsic modules, and limited preprocessor state.

## Important APIs/Data Structures
- Lexer/file-stack callbacks: `cmFortranParser_FilePush`, `FilePop`, and `Input`.
- Token-buffer helpers: `StringStart`, `StringAppend`, `StringEnd`.
- Parser callbacks encode semantic events: `RuleUse`, `RuleInclude`, `RuleModule`, `RuleSubmodule*`, preprocessor define/ifdef/else/endif handlers, and line-directive handling.
- `cmFortranSourceInfo` is the main output model with `Provides`, `Requires`, `Intrinsics`, and `Includes`.
- `cmFortranFile`, `cmFortranCompiler`, and `cmFortranParser_s` hold file-stack state, compiler naming conventions, scanner state, preprocessor definitions, and parse results.

## Control Flow
- The generated lexer/parser call back into the declared functions to mutate `cmFortranParser_s`.
- Parsing proceeds over a stack of source/include files rather than a single stream, allowing include expansion inline.
- Semantic callbacks record normalized `.mod`/submodule names into `cmFortranSourceInfo` while honoring `InInterface` and preprocessor-false-branch state.

## Dependencies
- Couples generated lexer/parser interfaces (`cmFortranLexer.h`, `cmFortran_yyparse`) with STL containers and C stdio.
- Uses `YY_EXTRA_TYPE` and related lexer macros to bind the scanner to `cmFortranParser_s`.

## Integration Points
- Serves CMake's Fortran dependency scanning pipeline by converting source text into module/include dependency sets.
- Exposes enough parser state for the generated lexer/parser sources to share a common object model.

## Risks
- The header mixes generated-parser conventions with hand-written state, so interface drift with lexer/parser generators would be costly.
- Preprocessor support is intentionally partial, which must be documented because downstream users may assume full conditional evaluation.

## Test/Build Signals
- Build signals include successful compatibility with generated lexer/parser code and macro definitions.
- Useful tests cover include recursion, module/submodule naming, interface suppression, and preprocessor branch handling limits.
