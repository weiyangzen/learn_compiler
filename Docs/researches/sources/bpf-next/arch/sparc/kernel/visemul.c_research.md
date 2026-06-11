# Research: sources/bpf-next/arch/sparc/kernel/visemul.c

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/visemul.c`
- Purpose: software emulation for VIS instructions not implemented by some hardware, mainly user-mode SIMD/pixel operations.
- Important symbols/config: opcode constants (`FPACK*`, `FMUL*`, `FCMP*`, `EDGE*`, `ARRAY*`, `BMASK`, `BSHUFFLE`), helpers like `edge()`, `array()`, `pformat()`, `pmul()`, `pcmp()`, and top-level `vis_emul()`.
- Dependencies/integration: called from `do_illegal_instruction()` in `traps_64.c`; uses user register-window access, FPU state (`FPUSTATE`), `gsr`, and perf emulation-fault accounting.
- Risks/study notes: the implementation assumes user mode (`BUG_ON` on privileged state) and directly mutates integer condition codes for `EDGE*` variants. This file is a compact reference for SPARC VIS semantics as actually emulated by Linux.
