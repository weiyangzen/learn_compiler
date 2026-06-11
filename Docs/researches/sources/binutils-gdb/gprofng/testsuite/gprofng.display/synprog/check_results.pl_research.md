# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/check_results.pl

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/check_results.pl`
Minimal post-processing wrapper that loads `acct.pm`, treats acct columns `1` and `2` as time fields, reads an acct file plus an `er_print` output file, creates a diff, and exits through `acct::set_retVal(0)`. Its integration role is test verdict generation for `synprog`; dependencies are Perl, `acct.pm`, and the caller providing two filenames, and the main study note is that validation policy lives almost entirely in `acct.pm`, not here.
