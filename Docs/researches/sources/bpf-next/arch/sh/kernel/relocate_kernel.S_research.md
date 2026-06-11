# Research: sources/bpf-next/arch/sh/kernel/relocate_kernel.S

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/relocate_kernel.S`
- Purpose: relocation stub copied into the kexec control page; saves complete register state, walks the kexec indirection list, swaps/copies pages into place, jumps to the new kernel, and optionally swaps back for kexec-jump.
- Integration: called directly from `machine_kexec()`; exports `relocate_new_kernel` and `relocate_new_kernel_size`. Risk/study: page handling uses swapping rather than one-way copying to support resume-to-old-kernel semantics.
