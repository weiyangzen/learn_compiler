# Research: sources/binutils-gdb/gas/testsuite/gas/bpf/jump-relax-ja.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/bpf/jump-relax-ja.s`
Relaxation-focused test for `ja` vs long-form `jal`, mixing in-range constants, defined labels, undefined symbols, and out-of-range labels separated by `.space`. It is binary-tooling-relevant because it verifies when GAS may or may not rewrite jump width.
