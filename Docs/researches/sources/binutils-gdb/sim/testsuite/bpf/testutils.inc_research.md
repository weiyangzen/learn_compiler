# Research: sources/binutils-gdb/sim/testsuite/bpf/testutils.inc

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/testutils.inc`
Minimal eBPF test harness macros: `pass` prints `"pass\n"` via helper call `7` and exits, `fail` exits `1`, and `fail_ne`/`fail_ne32` provide immediate/register equality assertions. Integration is simple but central: every BPF assembly testcase relies on these macros as its only oracle/output layer.
