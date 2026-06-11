# Research: sources/bpf-next/drivers/block/zram/Makefile

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/Makefile`
Purpose: object composition for the zram module. Important configuration: always builds `zcomp.o` and `zram_drv.o` into `zram-y`, and conditionally adds backend objects keyed by the backend config symbols from Kconfig. Integration role: this Makefile is the build bridge between Kconfig feature selection and the backend registry compiled into `zcomp.c`.

Risks/study notes: the compiled backend set must stay consistent with `backends[]` guards in `zcomp.c`; adding a new backend requires touching both places. `obj-$(CONFIG_ZRAM) += zram.o` means all selected pieces fold into one module/built-in object, not separate backend modules.
