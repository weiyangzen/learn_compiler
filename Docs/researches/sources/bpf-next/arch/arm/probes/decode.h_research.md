# Research: sources/bpf-next/arch/arm/probes/decode.h

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/decode.h`
- Purpose: shared interface and mini-DSL for building probe decode tables, plus arch-sensitive helpers for writing `pc` during simulated/emulated execution.
- Important symbols/config: `bx_write_pc()`, `load_write_pc()`, `alu_write_pc()`, `is_writeback(insn)`, `enum decode_type`, `enum decode_reg_type`, `REGS(...)`, `DECODE_*` macros, `union decode_action`, `struct decode_checker`, `probes_decode_insn()`.
- Dependencies: includes `asm/probes.h`, `asm/kprobes.h`, `asm/ptrace.h`; compile-time behavior changes with `__LINUX_ARM_ARCH__` and `CONFIG_THUMB2_KERNEL`.
- Integration role: every decode table and action/checker array in this subsystem is shaped by these types/macros; the register constraint DSL is the contract between decode tables and `decode_regs()` in `decode.c`.
- Risks: compile-time arch assumptions can bypass runtime probing; `bx_write_pc()` explicitly masks low bits to avoid unpredictable alignment, so misuse would corrupt control flow; register nibble ordering in `REGS()` is easy to misread.
- Study notes: the comments are essential documentation for how register validation and instruction rewriting cooperate during emulation.
