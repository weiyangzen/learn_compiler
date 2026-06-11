# Research: sources/bpf-next/arch/riscv/purgatory/entry.S

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/purgatory/entry.S`
- Purpose: assembly entry point for purgatory, setting up a small stack, preserving boot arguments, calling `purgatory()`, then jumping into the next kernel.
- Important symbols: `purgatory_start` initializes `sp` from `.Lstack`, saves hartid/FDT in `s0`/`s1`, calls `purgatory`, then loads `riscv_kernel_entry` and jumps to it; `riscv_kernel_entry` lives in `.data`.
- Dependencies: relies on C symbol `purgatory()` and an externally patched `riscv_kernel_entry` value.
- Integration/risk/study notes: this is tiny but ABI-critical; register preservation of `a0/a1` into saved regs is the handoff contract to the next image.
