# Research: sources/bpf-next/drivers/dax/hmem/device.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/hmem/device.c`
- Producer side for HMEM platform devices. Tracks active soft-reserved memory resources and registers a singleton `hmem_platform` device when HMEM ranges exist.
- Important symbols: `walk_hmem_resources()`, `hmem_register_resource()`, `hmem_init()`, global `hmem_active` resource tree, and `nohmem` module param.
- Dependencies / integration: scans soft-reserved resources and later feeds them to `dax_hmem` via the platform device. Exports `walk_hmem_resources()` for the consumer driver.
- Risks / study notes: resource registration is mutex-protected but intentionally minimal; `hmem_work()` is a placeholder. Once `platform_initialized` is set, later resources are only inserted into the tree, not re-triggering device creation logic.
