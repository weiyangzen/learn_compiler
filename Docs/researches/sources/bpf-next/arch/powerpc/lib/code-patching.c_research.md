# Research: sources/bpf-next/arch/powerpc/lib/code-patching.c

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/code-patching.c`
Core runtime text-patching engine for PowerPC, supporting single instructions, scalar words/ulongs, block instruction replacement, and branch synthesis/translation. Important pieces are `patch_instruction()`, `patch_instructions()`, `patch_branch()`, `raw_patch_instruction()`, `poking_init()`, per-CPU `patch_context`, and the two patching backends: direct kernel mapping vs temporary per-CPU `mm` for radix/SMP. Integration is with strict RWX, cpu-hotplug, TLB management, kprobes exclusion, and branch-form decoding; the main risks are IRQ-disabled patch windows, MM/TLB ordering, and branch relocation correctness across prefixed instructions.
