# Research: sources/bpf-next/arch/x86/boot/startup/la57toggle.S

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/startup/la57toggle.S`
Template 32-bit trampoline used by compressed boot code to toggle `CR4.LA57` while preserving 64-bit callee-save registers and reconstructing a 64-bit stack across the temporary mode switch. Important symbols are `trampoline_32bit_src` and `trampoline_ljmp_imm_offset`; the hard size cap enforced by `.org` is a key study note because `pgtable_64.c` assumes a fixed maximum code footprint.
