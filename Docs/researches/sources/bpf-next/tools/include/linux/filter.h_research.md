# Research: sources/bpf-next/tools/include/linux/filter.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/filter.h`
Purpose: BPF instruction-construction DSL for tools. Important symbols: register aliases (`BPF_REG_ARG1`, `BPF_REG_CTX`, `BPF_REG_FP`, etc.), `MAX_BPF_STACK`, and a large set of `struct bpf_insn` initializers such as `BPF_ALU64_REG`, `BPF_LDX_MEM`, `BPF_JMP_IMM`, `BPF_LD_IMM64`, `BPF_LD_MAP_FD`, `BPF_CALL_REL`, and `BPF_EXIT_INSN`. Dependencies/integration: depends on `linux/bpf.h`; this header is directly ABI-relevant because it shapes emitted BPF bytecode and pseudo-instruction encodings. Risk/study note: immediate widths, split 64-bit loads, pseudo-register/source fields, and helper ID math must match kernel verifier/JIT expectations exactly.
