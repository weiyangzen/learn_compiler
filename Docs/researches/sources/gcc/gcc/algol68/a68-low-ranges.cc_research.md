# Research: sources/gcc/gcc/algol68/a68-low-ranges.cc

## Purpose
This file manages lowering-time lexical ranges. It is the scope and statement-list infrastructure used to build GCC `BLOCK`, `BIND_EXPR`, statement lists, function bodies, and special serial-clause control flow.

## Important APIs/Data Structures
The central data structure is `struct range`, which tracks `frameless`, `names`, `decl_exprs`, `context`, `next`, `stmt_list`, `blocks`, `mode`, function metadata, and serial-clause state such as `clause_result_decl` and `clause_exit_label_decl`.
Core APIs include `a68_push_range`, `a68_pop_range`, `a68_push_stmt_list`, `a68_pop_stmt_list`, `a68_add_stmt`, `a68_add_decl`, `a68_add_decl_expr`, `a68_range_context`, and `a68_range_stmt_list`.
Function-specific entry points are `a68_push_function_range` and `a68_pop_function_range`.
Serial-clause support centers on `a68_push_serial_clause_range`, `a68_add_completer`, and `a68_pop_serial_clause_range`.

## Control Flow
Range creation pushes a new node onto a linked stack rooted at `current_range`.
Range popping either returns a bare statement list for frameless scopes or wraps the statements in a `BIND_EXPR` with a synthesized `BLOCK`.
Function ranges allocate `RESULT_DECL`, set `current_function_decl`, capture the final body, dump GENERIC, and finalize or register the function with cgraph.
Serial clauses are rewritten into single-exit form when completers exist: intermediate exits assign into `clause_result_decl` and jump to a shared exit label.
When `save_restore_stack` is enabled, nested range teardown is wrapped in `TRY_FINALLY_EXPR` around `BUILT_IN_STACK_RESTORE`.

## Dependencies
This file depends on many GCC GENERIC and cgraph APIs, plus the front end’s copy/reference helpers such as `a68_consolidate_ref` and `a68_low_dup`.
It also depends on builtin stack save/restore intrinsics and generated GTY support.

## Integration Points
Nearly every lowering module emits into the active range stack through `a68_add_stmt` and related helpers.
String construction, deep-copy loops, hidden helper functions, routine text lowering, and serial clauses all rely on this file’s scope and block management.

## Risks
This module encodes several nontrivial invariants: frameless declarations must bubble to the nearest real frame, last expressions must have clause-compatible types, and nested stack-save ranges must restore in the right order.
The postlude function uses `POSTINCREMENT_EXPR` while the comment says “Decrease sentinel,” which is a notable semantic inconsistency to inspect separately.
There is also a small memory-management smell in the serial-clause name construction where one allocated name string is not freed.

## Test/Build Signals
The file uses multiple `gcc_assert` checks and a final clause-type validation block that dumps trees before `gcc_unreachable` if the last statement type is wrong.
Successful generation of nested functions, scopes, serial clauses, and stack-restored local environments is the main end-to-end signal.

