# Research: sources/bpf-next/arch/loongarch/kernel/relocate.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/relocate.c`
Purpose: boot-time relocation and optional KASLR for the kernel image. Important symbols are `relocate_kernel`, `relocate_relative`, `relocate_absolute`, `determine_relocation_address`, `kaslr_disabled`, and panic notifier plumbing for reporting relocation offset. Dependencies include RELA/RELR dynamic relocation sections, absolute relocation metadata `__la_abs_*`, early firmware cmdline mapping, and random entropy sources. Integration role: copies the image to a randomized offset when enabled, adjusts relocation tables and embedded absolute instruction sequences, and preserves the effective offset for diagnostics. Risks/study notes: KASLR is disabled for several cmdline cases (`nokaslr`, some hibernation/resume paths, `kexec_file`); relocation correctness depends on hand-patching multi-instruction absolute address materialization sequences.
