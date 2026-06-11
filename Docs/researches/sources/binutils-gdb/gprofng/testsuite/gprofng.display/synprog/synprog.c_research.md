# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/synprog.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/synprog.c`
Main synthetic driver for gprofng display tests: it parses a dot-separated script through `commandline()`, dispatches workload verbs from `scripttab`, writes acct and IO-trace files, and can fork, clone, exec, popen, system, and signal itself to generate varied runtime patterns. Key pieces are `DEFAULT_COMMAND`, the per-verb `acctname/param/noverify` metadata, child accounting name propagation via `_SP_NAME`, and many workload functions (`cputime`, `recurse`, `sigprof`, `tailcallopt`, etc.); dependencies include `stopwatch.h`, external clock helpers, and helper TUs, while risks/study notes include intentional crash/error paths, obsolete `sigset`, global mutable child-state, `clone` stack management, format-string issues, and apparent real defects such as `do_forkexec/do_vforkexec` calling `execl` with uninitialized `arg0/arg1`.
