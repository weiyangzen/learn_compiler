# Research: sources/gcc/gcc/algol68/a68-low-clauses.cc

## Purpose
`a68-low-clauses.cc` is the main statement- and clause-lowering engine for Algol 68 structured control flow. It turns serial clauses, loops, conditionals, case/conformity clauses, collateral displays, closed/access clauses, labels, and related constructs into GCC GENERIC trees plus front-end-managed binding ranges.

## Important APIs and data structures
- Range/binding helpers from `a68.h` dominate this file: `a68_push_range`, `a68_pop_range`, `a68_push_serial_clause_range`, `a68_pop_serial_clause_range`, `a68_add_stmt`, `a68_add_decl`, `a68_add_decl_expr`, `a68_lower_tmpvar`, `a68_add_completer`.
- Label handling: `a68_lower_label`, `a68_lower_labeled_unit`.
- Serial/enquiry flow: `a68_lower_initialiser_series`, `a68_lower_serial_clause`, `a68_lower_enquiry_clause`.
- Structured control: `a68_lower_loop_clause`, `a68_lower_conditional_clause`, `a68_lower_case_clause`, `a68_lower_conformity_clause`.
- Data-display/control clauses: `a68_lower_collateral_clause`, `a68_lower_parallel_clause`, `a68_lower_closed_clause`, `a68_lower_access_clause`, `a68_lower_enclosed_clause`.
- Helpers `serial_clause_dsa`, `lower_unite_case_unit`, `lower_int_case_unit`, and `a68_lower_revelation_ludes` encode specific control-flow mechanics.

## Control flow
- Serial-clause lowering is incremental: child units/declarations are appended into the current statement list, and completers rewrite the last yielded expression into a clause-result assignment plus jump to the clause exit label.
- Loop lowering parses optional `FOR`, `FROM`, `BY`, `TO`, and `WHILE` parts, creates iterator temporaries when needed, computes defaults, checks termination each iteration, lowers the `DO` serial clause inside its own serial range, and manually tracks integer overflow on iterator increments.
- Conformity clauses evaluate a union-valued enquiry into a temporary, dispatch on union overhead, optionally bind specifier identifiers, assign into `result%`, and jump to a synthesized exit label.
- Integer case clauses follow the same `result%` plus `exit_label` pattern, but dispatch on ordinal position rather than union overhead.
- Conditional clauses create a boolean `enquiry%` declaration, lower the enquiry into the surrounding range, remove the last yielded boolean from the statement list, assign it into the temporary, then emit a `COND_EXPR` between lowered then/else serial-clause results.
- Collateral clauses branch by result mode: void clauses become sequential statement lists, flexible-row/string clauses build row displays, multi-dimensional displays allocate and populate merged element storage, and struct displays become constructors.
- Access clauses surround a controlled clause with generated prelude/postlude function calls for revealed modules.

## Dependencies
- Full GCC tree/build/fold stack.
- Nearly every major helper exported by `a68.h`: union helpers, row/multiple helpers, scope/range machinery, runtime option queries, temporary creation, duplication/consolidation helpers, and module/tag lookup.

## Integration points
- This file is the connective tissue between parser node shapes and lower-level arithmetic, row, union, declaration, and routine helpers defined elsewhere.
- Module access depends on tag/module information produced by parsing and semantic analysis.
- Runtime libcall-based error handling is delegated to helpers in other files, while this file supplies the control-flow skeleton that decides when they execute.

## Risks
- `parallel clause` is explicitly not implemented in parallel; it is currently lowered like a sequential collateral clause.
- Multi-dimensional row-display concatenation still contains `XXX` notes and uses memcpy-heavy logic with limited stride-aware validation, so trimmed/non-contiguous rows are a likely stress point.
- The file relies heavily on side effects in statement lists and range stacks; misordered `a68_add_stmt` / `a68_pop_*` calls would be hard to reason about and can silently distort clause semantics.
- Iterator overflow is manually encoded with bitwise arithmetic, which is subtle and target-width dependent.

## Test/build signals
- Many invariants are enforced with `gcc_assert`.
- Successful clause lowering depends on correct interaction with range-stack helpers; malformed trees often surface as wrong `TREE_TYPE`, missing labels, or non-void statements in unexpected positions.
- Runtime behavioral signals include module prelude/postlude calls and downstream runtime bounds/type checks triggered by expressions produced here.
