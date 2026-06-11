# Research: sources/bpf-next/arch/riscv/kernel/jump_label.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/jump_label.c`
- Purpose: architecture backend for static keys/jump labels by patching a 4-byte `nop` into a `jal` or back.
- Important symbols: `arch_jump_label_transform_queue()`, `arch_jump_label_transform_apply()`, `RISCV_INSN_JAL`.
- Dependencies: text patching, icache flush, early boot IRQ state.
- Integration role: generic jump-label core queues/apply calls into these routines to enable or disable branch patch sites.
- Risks: direct `jal` offset range is limited to ±524288 bytes; out-of-range sites trigger a warning and early return.
- Study notes: patching happens under `text_mutex` or with `riscv_patch_in_stop_machine` during early boot.
