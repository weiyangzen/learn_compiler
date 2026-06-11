# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/check_results.pl

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/mttest/check_results.pl`
- Purpose: Perl oracle for `mttest` profiling output.
- Important symbols/config: custom `read_acct()` wrapper, `@checkTime = (1, 2, 3)`, special failure if `acct::Acct{"*"}` exists, then `read_er_print_out` and `createDiff`.
- Dependencies: Perl, `File::Basename`, shared `acct.pm`.
- Integration role: validates the experiment’s accounting and printed analyzer output after the multithreaded test runs.
- Risks: comments explicitly note poor documentation of checker semantics; relies on harness conventions from `acct.pm`.
- Study notes: the explicit `"Signal lost"` check suggests this test is sensitive to missed thread/signal accounting.
