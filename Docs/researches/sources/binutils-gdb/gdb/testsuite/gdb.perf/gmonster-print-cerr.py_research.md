# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-print-cerr.py

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-print-cerr.py`
Perf driver for printing `gm_std::cerr` with cold symbol caches. For each run it selects the file, runs to `main`, flushes symbol cache before each sample, and measures `print gm_std::cerr`. Depends on `perftest.utils`. Study note: unlike the `ptype hello` test, it intentionally avoids pre-expanding symtabs.
