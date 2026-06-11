# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_trigger.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_trigger.c`
- **Purpose/integration:** IIO trigger/buffer device for external event inputs synchronized to the same FPGA clock domain as video. It creates an `IIO_ACTIVITY` channel, uses XDMA user IRQ 11 as the trigger source, pushes register `0xA0` plus timestamp into the buffer, and acks/re-enables via `0xB4`.
- **Risks/study notes:** Trigger enable/disable is directly wired to XDMA user IRQ masking. The raw read path refuses access while the IIO buffer is enabled, so userspace modes are intentionally exclusive.
