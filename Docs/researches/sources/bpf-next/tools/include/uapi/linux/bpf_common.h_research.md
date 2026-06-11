# Research: sources/bpf-next/tools/include/uapi/linux/bpf_common.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/bpf_common.h`
Purpose: core classic-BPF opcode/class definitions shared by userspace and kernel-facing tooling. Important symbols are the instruction decoding macros (`BPF_CLASS`, `BPF_SIZE`, `BPF_MODE`, `BPF_OP`, `BPF_SRC`) plus opcode constants (`BPF_LD`, `BPF_JMP`, `BPF_ADD`, `BPF_JEQ`, etc.) and `BPF_MAXINSNS` defaulting to 4096. Dependencies are minimal and purely macro-based; integration role is as the common base for other filter/BPF UAPI headers such as `filter.h`. Risks/study notes: this header mixes classic BPF and eBPF-era comments, so consumers must not assume all modern opcodes are defined here; semantics are bitfield-encoded and mistakes usually come from composing `code` incorrectly.
