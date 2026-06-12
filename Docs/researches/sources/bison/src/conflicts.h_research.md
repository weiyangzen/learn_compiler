# Research: sources/bison/src/conflicts.h

- Purpose: Declares the conflict-analysis layer that resolves, counts, reports, and frees parser conflict information.
- Important APIs/data structures: `conflicts_solve`, `conflicts_update_state_numbers`, `conflicts_print`, `conflicts_total_count`, `conflicts_output`, `conflicts_free`, `has_conflicts`; globals `expected_sr_conflicts` and `expected_rr_conflicts`.
- Control flow: Clients solve conflicts after LALR lookaheads are available, optionally renumber state references if unreachable states are removed, emit reports and totals, then free internal storage.
- Dependencies: `state.h`.
- Integration points: Bridges grammar expectations (`%expect`, `%expect-rr`), precedence/associativity metadata, counterexample generation, and report-file output.
- Risks: State renumbering is explicit and easy to forget; callers also depend on the module's hidden side effects on state transitions, lookaheads, and `errs` members.
- Test/build signals: Public count/report functions provide both machine-consumable totals and human-readable summaries for regression checks.
