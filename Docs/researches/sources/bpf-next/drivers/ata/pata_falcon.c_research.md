# Research: sources/bpf-next/drivers/ata/pata_falcon.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_falcon.c`
- Purpose/integration: PIO-only platform driver for Atari Falcon and Q40/Q60 PATA interfaces, using standard SFF libata with custom word-swapping data transfers.
- Key symbols/config: module param `data_swab` encodes per-drive byte-swap policy; `pata_falcon_data_xfer()` chooses swapped vs normal raw I/O based on drive number and whether the request is passthrough; `pata_falcon_set_mode()` forces all devices to PIO0; probe handles both pure-MMIO Falcon layouts and Q40 I/O-resource layouts, and falls back to polling if no IRQ resource exists.
- Risks/study notes: swap behavior depends on both `ap->private_data` and SCSI request type, so block-vs-passthrough differences matter; no hardware timing is programmed; IRQ-less mode is explicitly supported.
