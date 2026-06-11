# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_cmdq_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_cmdq_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC2_CMDQ` block.

Important symbols/configuration: global command-queue controls start at `0xE89000`; CQ programming/status lives around `0xE890B0`; CP messaging, local DMA offsets, fences, and debug status are at `0xE89120`-`0xE89188`; CQ buffer inspection is at `0xE89308/0xE8930C`.

Dependencies/integration role: per-instance address map for the same CMDQ design already visible in `TPC0_CMDQ`. Requires external mask definitions for safe use.

Risks: raw MMIO access and strong similarity to other instances make engine-selection bugs and incorrect field packing the main hazards.

Study notes: useful mainly as an address relocation table; compare against `TPC0_CMDQ` when checking that driver code parameterizes instance base correctly.
