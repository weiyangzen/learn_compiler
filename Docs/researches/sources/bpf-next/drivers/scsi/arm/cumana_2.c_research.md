# Research: sources/bpf-next/drivers/scsi/arm/cumana_2.c

Source group: `group-003179-769820a73791`
Grouped report: `Docs/researches/groups/group-003179-769820a73791_research.md`

## `sources/bpf-next/drivers/scsi/arm/cumana_2.c`
- Purpose: Cumana SCSI II driver for FAS216-based hardware, supporting optional real DMA plus board-specific interrupt and terminator control.
- Important symbols/config: ALATCH register bits control IRQs, terminators, DMA enable/direction, and 32-bit mode; `term[MAX_ECARDS]` is a module parameter; `cumanascsi_2_dma_setup()` builds scatterlists with `copy_SCp_to_sg()` and enables DMA for transfers `>= 512` or mandatory-DMA cases; host template wires `fas216_queue_command` and all `fas216_eh_*` handlers.
- Dependencies/integration: depends on `fas216`, `arm_scsi.h`, scatter-gather DMA mapping APIs, and Acorn ecard IRQ hooks (`ecard_setirq`); probe configures FAS216 timing/capabilities, requests IRQ and optional DMA channel, then calls `fas216_add()`.
- Risks/study notes: pseudo-DMA write support is effectively unimplemented (`printk("PSEUDO_OUT???")`), so non-DMA outbound transfers look suspect; fallback path returns `fasdma_pio` despite comments/capabilities referring to pseudo-DMA; no visible `dma_unmap_sg()` counterpart after `dma_map_sg()`; `remove()` calls `fas216_remove()` and then `scsi_host_put()` again, which is dangerous if `fas216_remove()` already drops the host reference.
