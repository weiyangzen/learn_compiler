# Research: sources/bpf-next/drivers/dma/ioat/sysfs.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/ioat/sysfs.c`
- Purpose: per-channel sysfs exposure for I/OAT capabilities, version, ring state, and interrupt coalescing.
- Important symbols/configuration: custom `ioat_sysfs_entry`; attributes `cap`, `version`, `ring_size`, `ring_active`, `intr_coalesce`; kobject lifecycle `ioat_kobject_add/del`; exported `ioat_ktype`.
- Dependencies/integration/risk/study notes: integrates with dmaengine channel devices and `init.c`/`dma.c` lifecycle; risk is mostly user-input handling and partial-init cleanup, with `intr_coalesce_store()` using a weak `sscanf()` check and `ring_size_show()` intentionally reporting usable ring size rather than raw allocation.
