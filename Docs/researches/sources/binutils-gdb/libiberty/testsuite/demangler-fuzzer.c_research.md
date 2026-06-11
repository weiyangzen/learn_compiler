# Research: sources/binutils-gdb/libiberty/testsuite/demangler-fuzzer.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/testsuite/demangler-fuzzer.c`
- Purpose: standalone random-input fuzz driver for `cplus_demangle`.
- Important symbols/config: random mangled symbol prefix `"_Z"`; tunables `MAXLEN`, printable range `ALPMIN..ALPMAX`, default loop bound `DEFAULT_MAXCOUNT`; CLI options `-h`, `-s`, `-m`.
- Dependencies/integration/risks/study notes: depends on `demangle.h`, `getopt`, `rand`, `time`, stdio/stdlib. It integrates as a crude stress tool rather than a correctness test. Risks: getopt string includes `t:` but there is no `'t'` handler, and demangler results are ignored/not freed, so long fuzz runs likely leak if `cplus_demangle` allocates.
