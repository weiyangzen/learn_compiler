# Research: sources/bpf-next/drivers/scsi/arm/powertec.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/powertec.c`
- Purpose: PowerTec FAS216-based SCSI driver with optional real DMA, board IRQ control, and terminator management through both proc and sysfs.
- Important symbols/config: board register map includes FAS216 window, interrupt status/control, reset control, and terminator control; `powertecscsi_dma_setup()` only permits real DMA when `FASCAP_DMA` is set and the core requests `fasdma_real_all`, otherwise it falls back to PIO; `term[MAX_ECARDS]` is a module parameter.
- Dependencies/integration: uses `fas216_*` core hooks, `arm_scsi.h` scatter-gather helpers, Acorn ecard IRQ ops, Linux DMA APIs, and a sysfs `bus_term` attribute on the card device.
- Risks/study notes: `device_create_file()` result is ignored; no visible `dma_unmap_sg()` after mapping; remove path repeats the same likely double-`scsi_host_put()` pattern after `fas216_remove()`; unlike `eesox`/`cumana_2`, there is no pseudo-DMA helper, so small or non-DMA-eligible transfers are pure PIO.
