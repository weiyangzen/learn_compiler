# Research: sources/bison/data/skeletons/glr2.cc

## Purpose
`glr2.cc` is Bison's C++ GLR parser skeleton. It is the generator template used when a grammar requests the C++ backend with GLR parsing, so it emits both parser class declarations and the runtime machinery needed for stack splitting, deferred semantic actions, ambiguity resolution, error recovery, and optional debug/error-reporting features.

## Important APIs/Data Structures
- `b4_shared_declarations`, `b4_yylex`, `b4_symbol_action`, `b4_call_merger`, and related `b4_*` macros define how grammar metadata is expanded into C++ code.
- `parser::glr_state` stores one node in the graph-structured stack: LR state number, input position, predecessor link, and either a resolved semantic value or a chain of deferred semantic options.
- `semantic_option` represents one deferred reduction alternative, including rule number, RHS state chain, next sibling option, and captured lookahead.
- `glr_stack_item` is the raw storage union used by the graph stack; it can hold either a `glr_state` or a `semantic_option`.
- `glr_state_set` tracks active stack tops during nondeterministic parsing, including deletion markers and lookahead-need flags.
- `state_stack` owns the expandable contiguous backing storage for `glr_stack_item` values and performs pointer-fixup when reallocation occurs.
- `parser::glr_stack` is the main runtime engine. It owns the lookahead symbol, exception buffer, top-of-stack set, and all parse/resolve/error-recovery operations.
- Generated helpers such as `yygetLRActions`, `yyLRgotoState`, `yyresolveValue`, `yyuserAction`, `yy_destroy_`, and `symbol_name` bridge runtime control flow with grammar-specific tables and user actions.

## Control Flow
- Generator setup happens first: it includes `c++.m4`, optionally includes `location.cc` and `variant.hh`, defines table emitters, and expands parser declarations.
- The emitted `parser::parse()` constructs a `glr_stack` and delegates the real work to `glr_stack::parse()`.
- `glr_stack::parse()` starts in deterministic mode. It repeatedly checks default reductions, fetches lookahead with `yyget_token()`, and uses `yygetLRActions()` to decide shift/reduce/error.
- When conflicts are present, control moves into nondeterministic mode. `yyprocessOneStack()` splits stacks, applies conflicting reductions on clones, and removes dead alternatives.
- Reductions flow through `yyglrReduce()`. Immediate reductions execute `yydoAction()` / `yyuserAction()`, while ambiguous reductions create deferred `semantic_option` chains with `yyglrShiftDefer()` and `yyaddDeferredAction()`.
- When the active stack set collapses back to one head, `yyresolveStack()` and `yyresolveStates()` walk unresolved nodes, execute deferred actions, merge equal/preferred options, and materialize final semantic values.
- Syntax errors route through `yyreportSyntaxError()` and `yyrecoverSyntaxError()`, which may discard lookahead, pop states, and shift the synthetic error token.
- Cleanup always funnels through `yy_destroy_`, `glr_state::destroy()`, and `popall_()` to avoid leaking semantic values across successful exits, aborts, and exception paths.

## Dependencies
- Includes `c++.m4` for core C++ skeleton macros, plus optional inclusion of `location.cc` and `variant.hh`.
- Consumes generated parser tables and grammar metadata such as `yypact`, `yytable`, `yydefact`, `yyr1`, `yyr2`, `yydprec`, `yymerger`, `yyimmediate`, `yystos`, and user action blocks.
- Uses standard C/C++ runtime facilities: `<algorithm>`, `<vector>`, `<stdexcept>`, `<string>`, `<cstring>`, `<setjmp.h>`, `malloc/free`, and optional `libintl.h` for translated diagnostics.
- Depends on optional `%define` features such as locations, token constructors, parse assertions, debug tracing, parse.error modes, and variant-based semantic values.

## Integration Points
- The file is the top-level C++ GLR skeleton, so it integrates directly with scanner entry points through generated `b4_yylex` calls.
- It invokes user semantic actions, `%printer`, `%destructor`, and merger functions by expanding grammar-owned `b4_user_actions`, `b4_symbol_actions`, and `b4_mergers`.
- `location.cc` shapes location handling, while `variant.hh` changes how semantic storage is constructed, copied, moved, and destroyed.
- Consumers of generated parsers interact with the emitted parser class, error hooks, debug stream accessors, and optional custom/detailed syntax error context APIs.

## Risks
- The runtime uses dense pointer arithmetic inside contiguous `glr_stack_item` storage. Any mismatch in relocation/fixup logic would corrupt predecessor or option links.
- Variant support is explicitly marked with several `FIXME` comments around user destructors and temporary value destruction, so semantic lifetime edge cases remain a maintenance hazard.
- Error recovery and ambiguity resolution share mutable lookahead/value state; double-destruction and stale-location bugs are easy to introduce if control flow changes.
- The file combines generator macros and a large embedded runtime, which makes local edits hard to reason about and raises regression risk across many `%define` combinations.

## Test/Build Signals
- The skeleton emits both header and implementation output through `b4_output_begin` / `b4_output_end`, so breakage usually shows up as generated C++ compile failures rather than m4-time failures alone.
- `parse.error` modes (`simple`, `verbose`, `custom`, `detailed`), debug mode, locations, and token constructors all have distinct code paths that need coverage.
- The `BISON_USE_PUSH_FOR_PULL` note is absent here; this runtime is strictly GLR pull parsing through `parser::parse()` and `glr_stack::parse()`.
- Presence of `YY_EXCEPTIONS`, `YYASSERT`, `YYDASSERT`, and `YY_IGNORE_*` macros indicates the generated code is expected to compile cleanly across exception/no-exception and warning-sensitive toolchains.
