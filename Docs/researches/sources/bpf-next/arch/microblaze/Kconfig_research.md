# Research: sources/bpf-next/arch/microblaze/Kconfig

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/Kconfig`
Purpose: main MicroBlaze architecture Kconfig, defining the arch symbol, feature selects, endian choice, boot defaults, MMU/highmem layout knobs, reset vector/kernel base/task size overrides, and optional MicroBlaze manager support. Key integration knobs are `CPU_BIG_ENDIAN`/`CPU_LITTLE_ENDIAN`, forced `MMU=y`, `CMDLINE*`, `HIGHMEM`, `LOWMEM_SIZE`, `KERNEL_START`, and `TASK_SIZE`. Risk/study note: many “advanced” layout options directly affect ABI/virtual address assumptions used later in `page.h`, `pgtable.h`, and boot image rules.
