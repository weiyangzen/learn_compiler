# Research: sources/bpf-next/drivers/scsi/gvp11.c

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/gvp11.c`
Purpose: Amiga Zorro GVP Series II SCSI driver using a WD33C93 core plus board-specific DMA engine and controller probe/reset logic. Important symbols: `struct gvp11_hostdata`, IRQ handler `gvp11_intr()`, DMA setup/stop with bounce-buffer fallback, `check_wd33c93()` probe heuristic, `gvp11_probe()/remove()`, Zorro device ID table, and the `gvp11_scsi_template`. Dependencies/integration: built atop the WD33C93 core (`wd33c93.h`), Amiga/Zorro platform APIs, DMA mapping, and custom register definitions from `gvp11.h`. Risks/study notes: DMA path has complex fallback from direct mapping to kmalloc bounce to chip-RAM bounce based on address mask constraints; there is controller-specific secret register initialization; probe logic intentionally verifies chip behavior rather than trusting product IDs.
