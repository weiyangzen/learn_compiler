# Research: sources/binutils-gdb/gprofng/testsuite/lib/acct.pm

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/lib/acct.pm`
Core comparison engine for the testsuite: it parses `.acct` files into `%Acct`, parses `er_print` output into `$Erp`, applies configurable diff rules and thresholds (`%RANGE`, `%Rules`, `@Comparison`), emits `diff.out`/`discrepancy.out`/helper scripts, and returns canonical error codes. It integrates directly with `check_results.pl` and optional side files like `rules.txt` and `caller_callee.out`; study notes are heavy global state, side-effectful file IO, string-format rounding before comparisons, and complex control flow in `doComp`/`checkUnknown` that effectively defines pass/fail semantics for these performance tests.
