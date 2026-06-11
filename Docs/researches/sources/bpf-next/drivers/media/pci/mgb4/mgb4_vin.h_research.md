# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_vin.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_vin.h`
- **Purpose/integration:** Defines VIN register layout, per-input static config (`dma_channel`, IRQs, register offsets), and runtime `mgb4_vin_dev` state including v4l2/vb2 objects, timing/padding, deserializer client, and optional debugfs regset.
- **Risks/study notes:** The `regs` layout mirrors the FPGA input register block and is the key to reading `vin_cfg[]` in `mgb4_vin.c`.
