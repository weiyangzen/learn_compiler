# Research: sources/bison/data/skeletons/glr.c

## Purpose
`glr.c` is Bison's generalized LR runtime skeleton for C. It emits both declarations and implementation for parsers that need stack splitting, deferred semantic actions, ambiguity resolution, and optional syntax-error recovery in the presence of parsing conflicts. It also doubles as the backend included by `glr.cc`.

## Important APIs/Data Structures
- Early M4-side interfaces: `b4_yyerror_args`, `b4_pure_formals`, `b4_lhs_value`, `b4_rhs_value`, `b4_lhs_location`, `b4_rhs_location`, and `b4_call_merger`.
- Core runtime types: `yyGLRState`, `yyGLRStateSet`, `yySemanticOption`, `yyGLRStackItem`, and `yyGLRStack`.
- Status and control enums/macros: `YYRESULTTAG`, `YYCHK`, `YYINITDEPTH`, `YYMAXDEPTH`, and `YY_RESERVE_GLRSTACK`.
- Key runtime functions: `yyFail`, `yyMemoryExhausted`, `yygetToken`, `yyuserAction`, `yyuserMerge`, `yydestroyGLRState`, `yygetLRActions`, `yyLRgotoState`, `yyglrShift`, `yyglrReduce`, `yysplitStack`, `yyresolveValue`, `yyresolveStack`, `yyprocessOneStack`, `yyreportSyntaxError`, and `yyrecoverSyntaxError`.
- Debug/syntax helpers: `yysymbol_name`, `yy_reduce_print`, `yypcontext_expected_tokens`, and stack-dump utilities.

## Control Flow
- The file begins with default `%define` setup and interface macros, carefully preserving C++ overrides when included from `glr.cc`.
- It emits shared declarations and explicitly orders header generation before implementation generation because union-based semantic setup currently depends on that order.
- The implementation section establishes parser-wide macro renames, portability includes, memory hooks, token-name tables, parser tables, and debug facilities.
- At runtime, parsing initializes a `yyGLRStack`, fetches lookahead tokens through `yygetToken`, and computes LR actions for each active stack.
- Conflicts cause stack splitting via `yysplitStack`; reductions may be deferred into `yySemanticOption` chains rather than executed immediately.
- Once ambiguity collapses or input is exhausted, the runtime resolves deferred values and locations, merges where needed, reports ambiguities or syntax errors, and finally compresses or frees stacks before returning accept, abort, or no-memory results.

## Dependencies
- `c.m4` interfaces and types unless `glr.cc` has already overridden them.
- Standard C headers such as `stdint.h`, `stdio.h`, `stdlib.h`, and `string.h`.
- Optional gettext/NLS support and parser-table data expanded from grammar metadata.
- User-provided semantic actions, destructors, printers, and merger functions injected by surrounding skeleton macros.

## Integration Points
- Selected by `c-skel.m4` for GLR and nondeterministic C parsers.
- Included verbatim by `glr.cc` after C++-specific macro remapping, making it the shared algorithmic core for C and C++ GLR parsers.
- Public parser ABI pieces such as `yyparse`, token translation, `YYSTYPE`, `YYLTYPE`, debug hooks, and syntax-error helpers are emitted from this file.
- The merger and deferred-action hooks integrate directly with grammar-level `%merge`, `%printer`, `%destructor`, and user actions.

## Risks
- This is one of the most complex files in the subset: algorithmic state, macro metaprogramming, and generated tables are tightly intertwined.
- Memory management is manual and spans split stacks, deferred semantic options, and optional stack growth, so leaks or stale pointers are plausible failure modes.
- The header-before-implementation ordering note is a concrete maintainability risk because it encodes a non-obvious generation dependency.
- C and C++ consumers share the same backend, so portability changes can have cross-language consequences.

## Test/Build Signals
- GLR grammar tests, especially ambiguous grammars and `%merge` cases, are the strongest validation path.
- Debug builds that exercise symbol printing, stack dumps, and ambiguity reports provide useful coverage of rarely used branches.
- Parse-error mode tests and out-of-memory or deep-stack scenarios are important because the file contains specialized error and recovery code.
