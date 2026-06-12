# Research: sources/gcc/gcc/algol68/a68-parser-top-down.cc

## Purpose
This file performs the front-end's top-down structural pass over the token tree. It validates major delimiter/control-structure balance, rewrites some token forms for bracket equivalence, isolates nested clauses into subtrees, and provides human-readable phrase summaries for parser diagnostics.

## Important APIs/data structures
- `a68_substitute_brackets(NODE_T *p)`: rewrites `SUB_SYMBOL`/`BUS_SYMBOL` into `OPEN_SYMBOL`/`CLOSE_SYMBOL` when bracket equivalence is enabled.
- `a68_phrase_to_text(NODE_T *p, NODE_T **w)`: summarizes a tree fragment into short diagnostic prose and identifies the best node to mark.
- `a68_top_down_parser(NODE_T *p)`: entry point that dispatches to packet/program parsing and then special passes for loops, formats, and access clauses.
- Internal recursive-descent helpers: `top_down_loop`, `top_down_begin`, `top_down_open`, `top_down_if`, `top_down_case`, `top_down_access`, `top_down_formats`, `top_down_particular_program`.
- Uses `NODE_T` trees annotated by token attributes and parser-generated `SUB`/`NEXT` links.

## Control flow
- `a68_top_down_parser` wraps the pass in `setjmp`/`longjmp` recovery via `A68_PARSER(top_down_crash_exit)`.
- It first distinguishes prelude packets (`MODULE_SYMBOL`) from ordinary programs, then runs structural passes for loops, formats, and access clauses.
- Clause-specific helpers walk forward through sibling token lists, detect required delimiters/keywords, and call `a68_make_sub` indirectly through parser helpers to branch out nested units into subtrees.
- Loop handling is specialized: `top_down_skip_loop_unit`, `top_down_skip_loop_series`, and `top_down_loop` recognize Algol 68 loop clauses even when embedded inside casts or formulas.
- Format/access handling is separate because those constructs have their own range rules and delimiters.
- On malformed structure, helpers emit diagnostics through `top_down_diagnose` or `tokens_exhausted` and abort the pass via `longjmp`.

## Dependencies
- Includes `a68.h` for node primitives, diagnostics, token/category predicates, and parser state.
- Includes `a68-pretty-print.h` to format `%e` attribute and line tokens in diagnostics.
- Relies on generic parser utilities from `a68-parser.cc` such as `a68_is_one_of`, `a68_whether`, `a68_get_good_attribute`, `a68_dont_mark_here`, `a68_attribute_name`, and `a68_strop_keyword`.
- Depends on global parser buffers in `A68(edit_line)` and uses `a68_bufcat` to compose messages.

## Integration points
- Called from `a68_parser` after lexical analysis and parenthesis checking but before standard-environment construction and bottom-up parsing.
- The subtrees it creates determine lexical range boundaries later used by symbol-table setup.
- Its diagnostics are the first structural feedback users get on malformed `IF`, `CASE`, `WHILE`, format, and access constructs.
- Bracket substitution directly affects how later passes interpret bounds and slices.

## Risks
- The pass depends on exact token sequencing in linked sibling lists; minor tree-shape changes elsewhere can break keyword matching.
- Error handling uses `longjmp`, so helper functions must keep no state that requires structured cleanup.
- Loop parsing contains explicit heuristics for cast/formula ambiguity; those are hard to reason about and easy to regress with new syntax.
- `a68_phrase_to_text` builds messages from shallow terminal windows, so misleading diagnostics are possible when earlier subtree construction is already wrong.

## Test/build signals
- The file is clearly part of the mandatory parse pipeline because `a68_parser` invokes it unconditionally after bracket-option handling.
- It contains targeted diagnostics and recovery points rather than asserts, so parser behavior on malformed input is an important signal.
- No local tests are embedded; practical verification would involve nested control structures, alternate bracket syntax, malformed delimiters, and format/access clauses to confirm both tree shaping and error messages.
