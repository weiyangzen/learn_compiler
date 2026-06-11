# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme4_rtr_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme4_rtr_regs.h`
Auto-generated register offsets for `MME4_RTR`, again following the `MME_RTR` prototype. Key symbols cover directional HBW/LBW arbiter settings, arbitration ceilings, read/write credit registers, debug arbiter controls, split coefficients/configuration and timeout counters, programmable HBW/LBW range tables, regulator status/result registers, and data scrambling enable/config.

This header depends on surrounding code to know register semantics and write values correctly; it is an address catalog, not an API. Integration role is configuring the MME4 router fabric inside the Goya accelerator. Risks are mostly operational: the many near-identical macro names are error-prone, and this file by itself cannot validate legal field values. Study note: `MME4_RTR` starts at `0x100100`, preserving the same block layout as earlier RTR instances.
