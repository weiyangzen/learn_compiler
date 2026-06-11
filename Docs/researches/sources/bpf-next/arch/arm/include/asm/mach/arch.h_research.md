# Research: sources/bpf-next/arch/arm/include/asm/mach/arch.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/mach/arch.h`
Purpose: machine-description contract for ARM platform registration. Key symbols are `struct machine_desc` fields covering IDs, DT compatibles, DMA/video ranges, low-power reservations, L2 config, SMP ops, and init/restart callbacks, plus `MACHINE_START`, `DT_MACHINE_START`, and iteration globals. Depends on reboot types, tags, and SMP configuration; this is the classic ARM board descriptor ABI. Risks/study: many boot-time decisions depend on these callbacks, but only boot code should access `machine_desc`.
