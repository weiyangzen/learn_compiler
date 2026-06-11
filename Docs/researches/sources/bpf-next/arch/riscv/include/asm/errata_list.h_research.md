# Research: sources/bpf-next/arch/riscv/include/asm/errata_list.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/errata_list.h`
Holds vendor errata alternative patch macros, including trap handler replacement, sfence.vma workarounds, pause opcode substitution, SVPBMT/T-Head MAE page-type synthesis, and cache block op alternatives. Dependencies include CSR, instruction encodings, hwcap, vendor IDs, and vendor extension headers; study notes are that this is the main bridge from feature/errata IDs to patched inline assembly behavior.
