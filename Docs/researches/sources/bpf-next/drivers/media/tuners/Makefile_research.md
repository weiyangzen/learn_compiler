# Research: sources/bpf-next/drivers/media/tuners/Makefile

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/tuners/Makefile`
- Purpose: build mapping from `CONFIG_MEDIA_TUNER_*` symbols to tuner objects.
- Important symbols/configuration: alphabetical `obj-$(CONFIG_...) += ...` list; `ccflags-y` adds the DVB frontends include path; `tda18271-objs` is a composite object.
- Dependencies: directly coupled to Kconfig symbol names and source filenames.
- Integration role: kernel build glue; determines object linkage and multi-object module composition.
- Risks: comment explicitly requires alphabetical sort by Kconfig name; drift between Kconfig and Makefile can silently orphan a driver.
- Study notes: use this file to locate the canonical object name and whether a driver is single-source or split.
