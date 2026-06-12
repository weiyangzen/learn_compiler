# Research: sources/cmake/Source/LexerParser/cmFortranParser.y

## Purpose
This file is the authoritative grammar for CMake's Fortran dependency parser. It defines which Fortran and preprocessor statements matter for dependency extraction and maps those statements onto `cmFortranParser` semantic callbacks.

## Important APIs/Data Structures
- `%define api.pure`, `%lex-param`, and `%parse-param` make the parser reentrant and scanner-driven.
- `%union { char* string; }` defines the semantic payload used for `WORD`, `STRING`, and `CPP_INCLUDE_ANGLE`.
- Token declarations cover language constructs (`MODULE`, `SUBMODULE`, `USE`, `INTERFACE`, `INCLUDE`, `END`) and preprocessor forms (`CPP_*`, `F90PPR_*`, `COCO_INCLUDE`).
- `%destructor { free($$); } WORD STRING CPP_INCLUDE_ANGLE` centralizes cleanup for heap-owned token strings.
- Semantic callbacks include `cmFortranParser_RuleUse`, `RuleUseIntrinsic`, `RuleModule`, `RuleSubmodule`, `RuleSubmoduleNested`, `RuleInclude`, `RuleDefine`, `RuleUndef`, `RuleIfdef`, `RuleIfndef`, `RuleIf`, `RuleElif`, `RuleElse`, `RuleEndif`, `RuleLineDirective`, and `SetInInterface`.

## Control Flow
- The grammar starts at `code`, a sequence of `stmt` productions.
- Each recognized statement triggers a targeted callback as soon as the production reduces.
- `USE` handling distinguishes plain `use mod`, `use :: mod`, and `use, intrinsic/non_intrinsic :: mod`; intrinsic modules are routed to a separate callback.
- `SUBMODULE` has dedicated productions for flat and nested parent syntax.
- `INTERFACE` sections only flip parser state; they do not emit dependency facts directly.
- `include`, `define`, `undef`, `ifdef`, `ifndef`, `if`, `elif`, `else`, and `endif` normalize multiple token spellings so C and Fortran preprocessor variants share the same semantic callbacks.
- `other: /* empty */ | other misc_code` absorbs nonessential trailing syntax, and `error EOSTMT` allows statement-level recovery.

## Dependencies
- Includes `cmFortranParser.h` for callback declarations and parser object access.
- Uses `cmConfigure.h`, `cmsys/String.h`, `stdlib.h`, and `string.h`.
- Relies on a companion lexer that emits the declared tokens and populates the scanner extra data with a `cmFortranParser*`.

## Integration Points
- This file generates both `cmFortranParser.cxx` and `cmFortranParserTokens.h`; those generated artifacts should be treated as downstream products of this grammar.
- Semantic actions assume the lexer allocates token text with `malloc`-compatible ownership because actions call `free` directly.
- Parser state is shared with the rest of the dependency scanner through the `cmFortranParser` object retrieved from `cmFortran_yyget_extra`.

## Risks
- The grammar intentionally tracks only dependency-relevant syntax, so legitimate Fortran statements outside this subset are discarded into `misc_code`; missing a newly relevant construct could produce incomplete dependency graphs.
- String ownership is manual and spread across actions plus `%destructor`, so changes to token types or allocation strategy need careful synchronization.
- Case handling for `intrinsic` and `non_intrinsic` is semantic-action logic, not grammar structure, which makes that behavior easy to overlook during modifications.
- The permissive recovery rule improves robustness but can mask parse regressions until dependency outputs are inspected.

## Test/Build Signals
- The file header documents the intended Bison invocation and states that the grammar must be translated to C and adapted for broad portability.
- Local correctness signals are the ability to regenerate `cmFortranParser.cxx` and `cmFortranParserTokens.h` cleanly and compile them against the parser interface.
- No direct tests live in this file; behavior is validated indirectly by dependency-scanning results and parser compilation.
