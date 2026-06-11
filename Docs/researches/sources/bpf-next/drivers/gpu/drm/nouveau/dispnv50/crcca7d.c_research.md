# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcca7d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcca7d.c`
- Purpose: Blackwell CRC backend using physical notifier addresses instead of DMA objects.
- Important symbols: `crcca7d_set_ctx()` writes `HEAD_SET_SURFACE_ADDRESS_{HI,LO}_CRC`; `crcca7d_set_src()` disables by clearing control plus address, or enables by setting source then control fields. Integration role: exported as `crcca7d` and reuses `crcc37d` entry parsing/status logic with the same notifier layout. Risk/study note: `primary_crc` is only assigned for SOR/SF cases; other nonzero source types are unsupported in visible code.
