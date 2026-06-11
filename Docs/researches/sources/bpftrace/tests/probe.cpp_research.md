# Research: sources/bpftrace/tests/probe.cpp

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/probe.cpp`
Purpose: verifies probe short-name aliases and case-insensitive probe parsing by comparing emitted BPF object bytecode for equivalent probe spellings. Important symbols: `gen_bytecode()` runs a near-full compile pipeline through LLVM/codegen and writes `ast::BpfObject` bytes; `compare_bytecode()` asserts equality; `probe_btf` enables BTF-backed tests for `fentry/fexit/iter`. Dependencies/integration: depends on attachpoint expansion, control-flow, BTF parsing, map sugar, named params, clang build, type system/resolver, resource analysis, and compile passes. Risks/study notes: byte-for-byte equality is a strong regression check but can be brittle if unrelated codegen changes alter object layout.
