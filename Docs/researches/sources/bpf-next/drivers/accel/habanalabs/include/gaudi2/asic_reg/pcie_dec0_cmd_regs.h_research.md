# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dec0_cmd_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dec0_cmd_regs.h`
Purpose: address map for the PCIe decoder command block’s `SWREG*` registers.

Important symbols/configuration: defines absolute addresses for `SWREG0-26` and `SWREG64-67`.

Dependencies: semantic meaning comes almost entirely from `pcie_dec0_cmd_masks.h`.

Integration role: provides the concrete MMIO endpoints for the command/IRQ/timeout/buffer-control interface described by the masks header.

Risks: without the mask header this file is opaque; callers should not hardcode magic offsets independently of the field definitions.

Study notes: read this together with the masks file; the register numbering is sparse but still contiguous enough to suggest a compact mailbox/control register block.
