# Research: sources/bpf-next/arch/loongarch/kernel/unaligned.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/unaligned.c`
- Emulates unaligned load/store instructions in software for both GPR and FPR accesses.
- `read_fpr()` / `write_fpr()` are large switch-based register shims that move scalar FP register contents to/from GPRs using inline assembly, with 32-bit and 64-bit variants.
- `emulate_load_store_insn()` decodes LoongArch instruction formats (`reg2i12`, `reg2i14`, `reg3`) to determine width, sign extension, FP-vs-GPR destination, and load/store direction; it then uses `unaligned_read()` / `unaligned_write()`.
- Successful emulation updates the destination register or FPR state, increments optional debugfs counters, and advances `regs` with `compute_return_era()`.
- Risks/study notes: only a subset of opcodes is handled; unsupported patterns fall through to `SIGBUS`; FP register access depends on whether the task currently owns the FPU versus only having thread-saved state.
