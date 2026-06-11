# Research: sources/bpf-next/include/uapi/linux/bpf_common.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/bpf_common.h`
Defines classic BPF/eBPF instruction encoding primitives for userspace-visible assemblers, verifiers, and tooling. Key symbols are the opcode class/size/mode/source extractors (`BPF_CLASS`, `BPF_SIZE`, `BPF_MODE`, `BPF_OP`, `BPF_SRC`) and the canonical opcode constants (`BPF_LD`, `BPF_JMP`, `BPF_ADD`, `BPF_JEQ`, etc.); `BPF_MAXINSNS` sets a default hard ceiling of 4096 instructions if not overridden. It has no direct includes, so it is a low-level dependency for BPF UAPI consumers that need stable bit layouts. Main risk is assuming these macros describe the full modern eBPF ISA: this file exposes core encoding fields, but many newer opcodes/types are intentionally not visible here.
