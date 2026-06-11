# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_cmdq_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc1_cmdq_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC1_CMDQ` command queue block.

Important symbols/configuration: the map mirrors `TPC0_CMDQ`, with globals at `0xE49000`, CQ control/status at `0xE490B0`-`0xE490FC`, CP messaging and fence registers at `0xE49120`-`0xE49188`, and CQ buffer inspection at `0xE49308/0xE4930C`.

Dependencies/integration role: depends on external mask/field definitions not included in this work item for `TPC1_CMDQ`. It provides the per-instance address relocation for the same command-queue programming model used on other TPCs.

Risks: the absence of a paired `tpc1_cmdq_masks.h` in this subset means consumers must source bit definitions elsewhere; cross-instance copy/paste bugs are likely because the register names differ only by engine index and base addresses.

Study notes: compare against `TPC0_CMDQ` to see the invariant sub-structure. Only the MMIO base changes.
