# Research: sources/bpftrace/src/bpf_assembler.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpf_assembler.h`
- Purpose: macro assembler helpers for constructing raw `struct bpf_insn` sequences.
- Important symbols: instruction macros like `BPF_ALU64_REG`, `BPF_MOV64_IMM`, `BPF_LD_IMM64`, `BPF_LD_MAP_FD`, `BPF_LDX_MEM`, `BPF_JMP_IMM`, `BPF_CALL_KFUNC`, `BPF_EXIT_INSN`.
- Dependencies: `<bpf/bpf.h>` instruction encodings.
- Integration role: low-level instruction synthesis, used notably in feature probing (`bpffeature.cpp`).
- Risks: pure macro layer, so misuse is unchecked at compile time beyond struct shape; this is effectively part of the verifier-facing ABI.
