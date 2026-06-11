# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cmdq_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cmdq_regs.h`
Purpose: auto-generated MMIO base offsets for the `TPC0_CMDQ` register block.

Important symbols/configuration: register map starts at `mmTPC0_CMDQ_GLBL_CFG0 = 0xE09000`; CQ registers occupy the `0xE090B0` region; CP messaging/fence/LDMA registers are around `0xE09120`-`0xE09188`; buffer inspection registers are at `0xE09308` and `0xE0930C`.

Dependencies/integration role: this file is the address side of the `TPC0_CMDQ` interface and is expected to be used together with `tpc0_cmdq_masks.h`. It is part of the hardware/software contract for direct register access.

Risks: the file exposes only raw addresses, so misuse depends entirely on the caller choosing the right width/order and mask definitions; address-family similarity with `TPC1/2/3_CMDQ` increases the risk of programming the wrong engine instance.

Study notes: the offsets show a compact, regular block layout. Comparing this map with the mask header is enough to reconstruct the full programming surface for one command queue instance.
