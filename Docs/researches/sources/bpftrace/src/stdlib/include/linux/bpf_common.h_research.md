# Research: sources/bpftrace/src/stdlib/include/linux/bpf_common.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/bpf_common.h`
- Purpose: minimal UAPI definition of classic BPF/eBPF instruction-class bitfields and a default instruction-count limit.
- Important symbols: `BPF_CLASS()`, `BPF_SIZE()`, `BPF_MODE()`, `BPF_OP()`, `BPF_SRC()` split an opcode byte; class constants (`BPF_LD`, `BPF_JMP`, etc.), operand-size constants (`BPF_W/H/B`), addressing modes (`BPF_IMM/ABS/IND/MEM/...`), ALU/JMP ops (`BPF_ADD`, `BPF_JEQ`, etc.), and source selectors (`BPF_K`, `BPF_X`).
- Integration role: shared ABI vocabulary for code that encodes/decodes BPF instructions or validates program size via `BPF_MAXINSNS`.
- Dependencies: standalone except for C preprocessor use.
- Risks/study notes: comments explicitly note `BPF_DW` as eBPF-only but leave it commented out here; consumers must know whether they are handling classic BPF or extended BPF semantics.
