# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/ld_imm64.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/ld_imm64.c`
Purpose: validation of `BPF_LD | BPF_IMM | BPF_DW` encoding rules, especially two-insn pairing, reserved fields, pseudo-map uses, and illegal jumps into the second half of a 64-bit immediate. Important symbols are `BPF_LD_IMM64`, raw split encodings, pseudo map-FD constants, and exact reject strings like `jump into the middle of ldimm64 insn` and `unrecognized bpf_ld_imm64 insn`. Integration role: hardens instruction decoding and loader/verifier agreement on 64-bit immediate ABI. Risks/study notes: this file is about binary instruction layout more than program semantics; the second insn of `ldimm64` is part of one logical instruction.
