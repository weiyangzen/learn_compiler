# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-isys-csi2-reg.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-isys-csi2-reg.h`
- Purpose: hardware register map and bit definitions for ISYS CSI-2 ports, hub, PPI2CSI, FE, and top-level IRQ routing.
- Key symbols/config: `CSI_REG_PORT_BASE(id)`, per-port IRQ base offsets, FE/PPI configuration enums, and top IRQ register offsets for both older IPU6 and MTL `V6` layouts; `IPU6_ISYS_UNISPART_IRQ_CSI2(port)` encodes how a port contributes four IRQ lines into the top-level interrupt word.
- Dependencies/integration/risks: consumed by ISYS probe/IRQ setup and CSI-2 driver code; register offsets are ABI-critical and platform-dependent; comments are useful for reconstructing signal routing, especially FE/CSI sync/stream-to-memory IRQ assignments.
