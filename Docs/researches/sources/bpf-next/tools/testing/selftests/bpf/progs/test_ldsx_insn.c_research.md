# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ldsx_insn.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ldsx_insn.c`
Instruction/codegen selftest for sign-extending loads from read-only maps, mutable globals, probed struct args, and context fields. Important symbols are the architecture/Clang gate in `skip`, the `rdonly_map_prog`, `map_val_prog`, fentry struct-arg program, getsockopt/tc programs, and the inline asm forcing an `s8` ctx load. It integrates as ISA-lowering validation for `ldsx`-style behavior.
