# Research: sources/bpftool/include/linux/filter.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/filter.h`
Defines convenience macros for constructing `struct bpf_insn` literals: ALU, MOV, EXIT, JMP/JMP32, and helper calls (`BPF_EMIT_CALL`). It depends on `linux/bpf.h` opcode macros and is ABI-relevant because it shapes emitted instruction encodings.

Study note: this header is useful when tracing how bpftool or related helpers synthesize raw BPF programs without assembler/frontend involvement.
