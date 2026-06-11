# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_cmdq_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_cmdq_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC3_CMDQ` command queue block.

Important symbols/configuration: same layout pattern as prior CMDQ blocks, with global control/status at `0xEC9000`, CQ programming at `0xEC90B0+`, CP messaging/LDMA/fences at `0xEC9120+`, and CQ buffer readback at `0xEC9308/0xEC930C`.

Dependencies/integration role: per-instance address map for command queue management on TPC3. It relies on a matching masks/spec source not included here.

Risks: practically all risks are integration risks: wrong-instance selection, wrong field definitions sourced elsewhere, or incorrect sequencing of CQ/CP programming.

Study notes: by this point the CMDQ pattern is fixed and only the base address changes. This file is mainly evidence of hardware replication and a concrete source of the TPC3 MMIO base.
