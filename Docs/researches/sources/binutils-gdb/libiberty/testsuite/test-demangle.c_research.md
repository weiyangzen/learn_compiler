# Research: sources/binutils-gdb/libiberty/testsuite/test-demangle.c

Source group: `group-000527-cc20a82f80a2`
Grouped report: `Docs/researches/groups/group-000527-cc20a82f80a2_research.md`

## `sources/binutils-gdb/libiberty/testsuite/test-demangle.c`
- Purpose: data-driven demangler regression harness reading triples of option/input/expected-output lines from stdin.
- Important symbols/config: resizable `struct line`; `get_line`; `protect_end` can place strings against an unmapped page; supports `--format`, `--no-params`, ctor/dtor probes, and return-type formatting flags.
- Dependencies/integration/risks/study notes: depends on `libiberty.h`, `demangle.h`, `xmalloc/xrealloc`, optional `mmap`. It is the main semantic verifier for demangling tables. Risks: parse-error `continue` statements inside option parsing only continue the inner loop, so a malformed option can still fall through into execution, and `mmap` failure is checked against `NULL` rather than `MAP_FAILED`.
