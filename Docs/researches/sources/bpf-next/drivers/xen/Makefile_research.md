# Research: sources/bpf-next/drivers/xen/Makefile

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/xen/Makefile`
- Purpose: object composition for the Xen driver subtree.
- Important symbols/config: unconditional core objects (`grant-table.o`, `features.o`, `balloon.o`, `manage.o`, `time.o`, `events/`, `xenbus/`), conditional dom0 objects, multi-object module groupings like `xen-gntdev-y`, and feature-specific additions such as `grant-dma-ops.o`.
- Dependencies/integration: directly realizes `drivers/xen/Kconfig` symbols; `events/Makefile` further expands the event-channel implementation.
- Risks: mixed `obj-y`, `obj-m`, and composite-object patterns mean symbol ownership depends on config; `CFLAGS_features.o := -fno-stack-protector` is a special build quirk.
- Study notes: use this as the index of which Xen files are always present versus optional add-ons.
