# Research: sources/bpf-next/drivers/scsi/atp870u.c

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

## `sources/bpf-next/drivers/scsi/atp870u.c`
Purpose: full legacy PCI SCSI host driver for ACARD AEC-6710/6712/67160/67162 family. It owns probe/remove, chip-specific init, device discovery/negotiation, request queueing, DMA setup, and interrupt-driven completion.

Important symbols/configuration:
- `atp870u_intr_handle()`: central ISR; decodes controller status, handles reselection, DMA restart, transfer accounting, and command completion.
- `atp870u_queuecommand_lck()` + `send_s870()`: SCSI midlayer entry and hardware submit path. `send_s870()` builds PRD tables from `scsi_dma_map()` SG lists and kicks PCI DMA.
- `tscam()` / `fun_scam()`: SCAM bus-ID assignment logic before normal scan.
- `atp870_init()`, `atp880_init()`, `atp885_init()`: per-chip register layout/setup paths.
- `atp_is()`: synchronous bus scan plus INQUIRY, wide negotiation, sync negotiation, and limited Ultra3/LVD probing.
- `atp870u_probe()`, `atp870u_remove()`, `atp870u_template`, `atp870u_driver`: PCI/SCSI registration surface.

Dependencies:
- Linux PCI, DMA, IRQ, proc/seq, and SCSI host APIs.
- Hardware access is raw `inb/outb/inw/outw/inl/outl` through small wrappers (`atp_readb_io`, `atp_writeb_pci`, etc.).
- Relies on constants/types from `atp870u.h` and PCI IDs from kernel headers.

Integration role:
- Registers as a `pci_driver`, allocates a `Scsi_Host`, then exposes commands through `scsi_host_template.queuecommand`.
- Uses per-target coherent PRD tables and per-channel queues; completion calls `scsi_done()` after `scsi_dma_unmap()`.

Risks:
- Large amount of magic register programming and status codes; correctness is hardware-contract-dependent.
- Busy-wait loops are common; several have weak/no timeout handling.
- Concurrency state (`last_cmd`, `working`, `in_snd`, `in_int`) is hand-rolled and fragile.
- `atp_is()` contains a comment flagging a possible merge bug in the non-880/885 path.
- `atp870u_abort()` is effectively diagnostic only; it logs state and returns `SUCCESS`, so EH recovery is intentionally incomplete.
- PRD math updates DMA addresses/lengths in-place; easy area for off-by-one or endian mistakes.

Study notes:
- Best execution trace is `queuecommand -> send_s870 -> DMA/register start -> atp870u_intr_handle -> scsi_done`.
- Device discovery happens before normal SCSI scan: `probe -> init_tables -> chip init -> tscam/atp_is -> request_irq -> scsi_add_host -> scsi_scan_host`.
- The file is strongly split by chip family: plain 870/876, 880, and 885 dual-channel behavior.
