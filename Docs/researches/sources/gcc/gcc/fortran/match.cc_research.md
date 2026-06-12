# Research: sources/gcc/gcc/fortran/match.cc

## Purpose
`match.cc` is the main statement and token matcher for the GNU Fortran front end. It converts scanner state in `gfc_current_locus` into parser-side objects such as `new_st`, `gfc_expr`, iterators, labels, and block state. The file mixes low-level lexical helpers like `gfc_match_char`, `gfc_match_name`, and `gfc_match_intrinsic_op` with high-level statement recognizers such as `gfc_match_if`, `gfc_match_do`, `gfc_match_allocate`, `gfc_match_call`, and many other Fortran construct matchers.

## Important APIs and Data Structures
- Global parser state:
  `gfc_matching_ptr_assignment`, `gfc_matching_procptr_assignment`, `gfc_matching_prefix`, `select_type_stack`, and `type_param_spec_list` steer context-sensitive parsing.
- Core matcher API:
  `gfc_match`, `gfc_match_char`, `gfc_match_space`, `gfc_match_eos`, `gfc_match_name`, `gfc_match_symbol`, `gfc_match_sym_tree`, `gfc_match_intrinsic_op`, `gfc_match_parens`, `gfc_match_type_spec`, and `gfc_match_iterator`.
- Statement builders:
  high-level entry points populate `new_st` with `gfc_exec_op`, labels, expressions, alloc lists, iterators, and nested `gfc_code` blocks.
- Key structures touched repeatedly:
  `gfc_expr`, `gfc_symbol`, `gfc_symtree`, `gfc_iterator`, `gfc_forall_iterator`, `gfc_alloc`, `gfc_actual_arglist`, `gfc_state_data`, `gfc_code`, `gfc_ref`, and `gfc_typespec`.
- Utility conversion:
  `gfc_op2string` maps `gfc_intrinsic_op` enum values to diagnostic text.

## Control Flow
- The file starts with generic helpers that advance or restore `gfc_current_locus` depending on `MATCH_YES`, `MATCH_NO`, or `MATCH_ERROR`.
- Low-level matchers usually follow a transactional pattern:
  snapshot the current locus, attempt to recognize syntax, emit errors only when the grammar is committed, and restore the locus on rejection.
- Higher-level statement matchers layer on top of those helpers.
  `gfc_match_assignment` matches `lvalue = rvalue`, rejects constant lvalues, records symbol references, and writes `EXEC_ASSIGN` into `new_st`.
- `gfc_match_pointer_assignment` temporarily sets the pointer-assignment context flags before parsing the right-hand side, then resets them and emits `EXEC_POINTER_ASSIGN`.
- `gfc_match_if` is a central dispatcher.
  It first parses the condition, distinguishes arithmetic IF, block IF, and simple IF, and for simple IF repeatedly replays parsing because symbol undo information is shallow. It tries assignment, pointer assignment, then keyword-driven statement matchers, finally wraps the matched action into an `EXEC_IF` block.
- `gfc_match_do` branches among infinite `DO`, `DO WHILE`, `DO CONCURRENT`, and indexed `DO`. `DO CONCURRENT` has the densest local control flow, including locality-spec parsing, reduction operator decoding, standards gating, and cleanup paths.
- Resource-management statements like `gfc_match_allocate`, `gfc_match_nullify`, and `gfc_match_deallocate` build linked lists, validate language constraints, and route all failures through explicit cleanup labels.
- Other clusters handle control constructs (`SELECT TYPE`, `SELECT RANK`, `WHERE`, `FORALL`), image-control statements, labels, calls, and declaration-adjacent constructs.

## Dependencies
- Direct includes:
  `gfortran.h`, `match.h`, and `parse.h` provide the front-end state, enums, structures, and parser integration points.
- The file depends heavily on services declared elsewhere:
  scanner utilities, symbol-table mutation and undo, intrinsic lookup, expression constructors, standards notifications, label reference tracking, and diagnostics.
- Many semantic helpers are called during matching rather than deferred:
  examples include `gfc_check_do_variable`, `gfc_type_compatible`, `gfc_find_state`, `gfc_notify_std`, `gfc_reference_st_label`, and `gfc_use_derived`.

## Integration Points
- This file is effectively the bridge between the scanner and the parse tree builder.
  Successful matchers leave a fully populated `new_st` or derived structure for later resolution and code generation passes.
- `match.h` exports many of these functions, allowing other front-end modules to invoke statement- or expression-level parsing entry points.
- `matchexp.cc` is a close collaborator: `match.cc` delegates expression parsing through format strings like `%e` and direct calls such as `gfc_match_expr`.
- `parse.h` integration matters because block constructs, labels, and nested `gfc_code` chains become part of the larger program-unit parse state.

## Risks
- The file is large and stateful, so regressions are easy when changing control flow or restoring loci incorrectly.
- Many functions mix syntax recognition with semantic checks; moving or reordering checks can silently change accepted grammar, diagnostics, or standard-conformance behavior.
- The repeated parse-and-undo strategy in `gfc_match_if` and the deep cleanup logic in `ALLOCATE`/`DO CONCURRENT` make memory ownership and symbol-table rollback easy failure points.
- Context globals such as pointer-assignment flags and `type_param_spec_list` are vulnerable to leakage if error exits bypass reset/free paths.
- DEC structure member parsing in `gfc_match_member_sep` is intentionally ambiguous-handling code; any change there can alter longstanding compatibility behavior.

## Test/Build Signals
- There is no standalone build logic in this file; correctness is exercised indirectly by building the Fortran front end and running gfortran parser/semantics tests.
- High-risk areas for regression tests are:
  simple vs block vs arithmetic IF disambiguation, `DO CONCURRENT` locality/reduction parsing, pointer assignment context, DEC structure dotted-member syntax, and `ALLOCATE`/`DEALLOCATE` constraint diagnostics.
- Because many branches emit standard-version diagnostics, tests should verify both acceptance/rejection and the exact standard gating behavior.
