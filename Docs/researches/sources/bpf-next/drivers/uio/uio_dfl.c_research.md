# Research: sources/bpf-next/drivers/uio/uio_dfl.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/uio/uio_dfl.c`
- Purpose: generic UIO binding for selected Intel DFL features, exporting their MMIO region directly to userspace.
- Important symbols/config: `uio_dfl_probe()`, `uio_dfl_ids[]`, and the simple physical map setup into `uioinfo->mem[0]`.
- Dependencies: DFL bus framework and UIO core.
- Integration role: minimal resource-to-UIO adapter; no IRQ support yet (`UIO_IRQ_NONE`).
- Risks: userspace gets direct MMIO access with no in-kernel protocol enforcement; feature ID table is selective and static.
- Study notes: one of the smallest UIO drivers here; useful as a template for memory-only devices.
