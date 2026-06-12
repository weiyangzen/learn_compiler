# Research: sources/gcc/gcc/algol68/a68-parser-victal.cc

## Purpose
This file performs a dedicated VICTALITY check over declarers after bottom-up parsing. Its job is to enforce whether declarers, bounds, and declarer packs are used in actual, formal, or virtual contexts, producing targeted syntax/semantic diagnostics that the general parser does not enforce during reduction.

## Important APIs/data structures
- `a68_victal_checker(NODE_T *p)`: exported tree walk that dispatches to specialized checks by construct kind.
- `victal_check_declarer(NODE_T *p, int x)`: core recursive predicate for verifying declarer shape against marker values such as `ACTUAL_DECLARER_MARK`, `FORMAL_DECLARER_MARK`, and `VIRTUAL_DECLARER_MARK`.
- Specialized helpers validate packs and declarations: `victal_check_formal_pack`, `victal_check_routine_pack`, `victal_check_structure_pack`, `victal_check_union_pack`, `victal_check_mode_dec`, `victal_check_variable_dec`, `victal_check_identity_dec`, `victal_check_routine_text`, `victal_check_operator_dec`, `victal_check_cast`.
- Main data type is `NODE_T`; the pass is purely structural and diagnostic, not a symbol-table builder.

## Control flow
- `a68_victal_checker` recursively scans the tree and branches on top-level declaration/cast/routine/generator node kinds.
- Each specialized checker descends into relevant packs or declarers, often using boolean accumulators to collect validity across lists.
- `victal_check_declarer` handles the actual grammar distinctions: longety/shortety, standard and indicant declarers, refs/flex, actual vs formal vs virtual bounds, structs, unions, and procs.
- When a mismatch is found, the code typically emits a precise `a68_error` but continues traversal so other local issues can also be reported.

## Dependencies
- Includes `a68.h` and depends on the common node macros/predicates (`IS`, `IS_REF`, `IS_FLEX`, `a68_is_one_of`).
- Uses the global diagnostic entry point `a68_error`.
- Recursively reuses `a68_victal_checker` from inside helpers to validate nested subtrees such as bounds or unit expressions.

## Integration points
- Called from `a68_parser` immediately after `a68_bottom_up_error_check` and before final symbol-table finalization.
- Serves as a cleanup phase for declarer correctness that the bottom-up parser intentionally postpones.
- Its result gates later passes; if it emits errors, later mode and scope stages are skipped by the main parser pipeline.

## Risks
- The marker-driven recursion is compact but easy to misread; incorrect marker propagation would silently blur formal/actual/virtual distinctions.
- Union and proc handling intentionally enforce formal declarers in nested positions; grammar changes there would require coordinated updates.
- Because the pass continues after some errors, subsequent diagnostics may depend on partially invalid subtree assumptions.

## Test/build signals
- Its single exported API in `a68.h` and placement in `a68_parser` show it is a required semantic validation stage.
- There are no local assertions or tests; the main signal is whether invalid declarer forms in mode, variable, identity, generator, operator, routine, and cast contexts produce the expected error class.
- Representative verification cases include mismatched formal vs actual bounds, malformed `PROC` parameter declarers, and invalid union/struct packs.
