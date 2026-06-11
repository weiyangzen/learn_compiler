# Research: sources/bpf-next/drivers/ssb/ssb_private.h

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/ssb/ssb_private.h`
Internal SSB header collecting feature-gated declarations, inline no-op stubs when host support is disabled, shared helper prototypes, and `struct ssb_freeze_context`. It is the glue layer between host backends (`pci.c`, `pcmcia.c`, `sdio.c`), scan/SPROM logic, and core drivers. Main study point is the heavy `CONFIG_*` gating: callers may silently get stubbed success paths, so behavior depends strongly on build configuration.
