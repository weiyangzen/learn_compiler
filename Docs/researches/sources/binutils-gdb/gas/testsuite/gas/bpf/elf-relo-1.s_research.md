# Research: sources/binutils-gdb/gas/testsuite/gas/bpf/elf-relo-1.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/bpf/elf-relo-1.s`
ELF relocation test defining data symbols `foo`/`bar`, function `baz`, and using `lddw`, `mov`, and `call` against local/undefined symbols. It is ABI/object-format relevant because BPF relocation rules differ for `lddw`, direct data references, and calls.
