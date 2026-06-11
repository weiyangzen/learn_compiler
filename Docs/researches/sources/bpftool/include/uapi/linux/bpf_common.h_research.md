# Research: sources/bpftool/include/uapi/linux/bpf_common.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/bpf_common.h`
- Purpose: minimal UAPI header for classic BPF/eBPF instruction encoding constants. It defines bit masks/macros used to decode instruction class, size, mode, ALU/JMP op, and source operand.
- Important symbols: `BPF_CLASS`, `BPF_SIZE`, `BPF_MODE`, `BPF_OP`, `BPF_SRC`; opcode constants like `BPF_LD`, `BPF_JMP`, `BPF_ADD`, `BPF_JEQ`, `BPF_K`, `BPF_X`; `BPF_MAXINSNS` defaults to `4096`.
- Dependencies: standalone except for preprocessor guards; consumed by code that parses raw BPF instructions.
- Integration role: `cfg.c` uses `BPF_CLASS`, `BPF_OP`, `BPF_JMP`, `BPF_JMP32`, `BPF_CALL`, `BPF_EXIT`, `BPF_JA`, and `BPF_PSEUDO_CALL`-adjacent instruction semantics to split CFGs.
- Risks: this is ABI-defining material; any mismatch with kernel UAPI changes instruction decoding and control-flow analysis. `BPF_MAXINSNS` fallback can diverge if kernel/userspace disagree.
- Study notes: distinguishes classic BPF layout and comments on eBPF `BPF_DW`; good starting point for understanding branch classification in bpftool CFG logic.
