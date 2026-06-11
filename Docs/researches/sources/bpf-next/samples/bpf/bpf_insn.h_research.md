# Research: sources/bpf-next/samples/bpf/bpf_insn.h

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/bpf_insn.h`
Macro mini-library for constructing raw `struct bpf_insn` sequences in C, covering ALU, MOV, immediate loads, map-fd pseudo loads, memory ops, atomic ops, jumps, raw instructions, and exit. It depends on kernel BPF opcode macros/types defined elsewhere and is heavily used by manual-program examples like `sock_example.c` and `cookie_uid_helper_example.c`. Integration role is to let userspace samples generate verifier-ready instruction arrays without assembly or ELF objects. Risks are ABI correctness and readability: there is no safety layer, so wrong register/off/imm choices fail only at verifier/runtime.
