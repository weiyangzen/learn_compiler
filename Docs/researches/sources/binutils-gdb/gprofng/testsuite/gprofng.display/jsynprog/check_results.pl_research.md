# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/check_results.pl

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/check_results.pl`
- Purpose: compare collected accounting data and `er_print` output for the `jsynprog` display test.
- Important symbols/config: loads `acct.pm`, calls `readAcct`, `read_er_print_out`, `createDiff`, `set_retVal`.
- Dependencies: Perl, shared `acct.pm` test helper, two input files from harness arguments.
- Integration role: post-processing oracle for the synthetic workload’s expected report structure/timing buckets.
- Risks: hardcodes Perl path fallback to `/usr/dist/exe/perl`, which is environment-specific.
- Study notes: `@checkTime = (1, 2)` implies only selected timing columns/rows are validated, but the meaning lives in `acct.pm`.
