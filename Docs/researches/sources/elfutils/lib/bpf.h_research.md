# Research: sources/elfutils/lib/bpf.h

Source group: `group-004707-20718ec96a3a`
Grouped report: `Docs/researches/groups/group-004707-20718ec96a3a_research.md`

## `sources/elfutils/lib/bpf.h`
- **Purpose:** Minimal local replacement for selected `linux/bpf.h` definitions.
- **Important symbols/configuration:** Defines classic/eBPF opcode class macros, ALU/JMP sub-opcodes, width/addressing constants, `BPF_PSEUDO_MAP_FD`, `MAX_BPF_REG`, and a compact `struct bpf_insn`.
- **Dependencies/integration:** Depends only on `<stdint.h>`. Intended to decouple elfutils code from kernel header availability or version drift.
- **Risks/study notes:** It is explicitly minimal, so code including it must not assume full kernel UAPI coverage. Bitfield layout in `struct bpf_insn` is ABI-sensitive and compiler-dependent in principle, though this mirrors common kernel-style declarations.
