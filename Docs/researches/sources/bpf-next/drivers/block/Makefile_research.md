# Research: sources/bpf-next/drivers/block/Makefile

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/Makefile`
Purpose: build manifest for block drivers.

Important symbols/configuration: `obj-$(CONFIG_...)` mappings define which objects/subdirs build; `aoe` builds as a composite object from `drivers/block/aoe/`; `amiflop.o` is built under `CONFIG_AMIGA_FLOPPY`; `ccflags-y += -I$(src)` exposes local headers for trace events.

Dependencies/integration: mirrors the options in `drivers/block/Kconfig`; composite targets like `swim_mod-y` and directory targets like `xen-blkback/` or `drbd/` rely on subordinate Makefiles.

Risks: wrong config/object wiring changes module contents silently; composite object ordering can matter for init/exit symbol resolution.

Study notes: for this subset, it shows that AoE is a single linked module/object assembled from six source files.
