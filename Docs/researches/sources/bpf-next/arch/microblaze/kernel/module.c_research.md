# Research: sources/bpf-next/arch/microblaze/kernel/module.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/module.c`
MicroBlaze module relocation handler. `apply_relocate_add()` patches `R_MICROBLAZE_32`, `R_MICROBLAZE_64`, and `R_MICROBLAZE_64_PCREL` relocation forms, and `module_finalize()` flushes D-cache after load; it depends on ELF relocation encoding and cacheflush. Risk is limited relocation coverage: unknown or lightly handled types fail load or silently no-op.
