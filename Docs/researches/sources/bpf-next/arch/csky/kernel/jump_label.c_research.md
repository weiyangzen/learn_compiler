# Research: sources/bpf-next/arch/csky/kernel/jump_label.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/jump_label.c`
Provides runtime static-key patching by rewriting a 32-bit NOP pair into a branch or back. `arch_jump_label_transform` computes a BSR-relative offset, validates range/alignment, writes with `copy_to_kernel_nofault`, and flushes icache. Integration is generic jump-label/static-branch infrastructure; risk is limited branch reach and correctness of patched instruction pairs.
