# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme6_rtr_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme6_rtr_regs.h`
Auto-generated offset definitions for the `MME6_RTR` instance. Important symbol families remain the same as the other router headers: HBW/LBW arbitration knobs, credit limits, debug arbitration, split coefficient/configuration and timeout controls, HBW/LBW address-range tables, regulator read/write result registers, and scrambler settings.

This file integrates as the address layer for programming the sixth MME router. It depends on external code for MMIO access and for any field packing/unpacking, because only full-register offsets are defined. Risks: nearly identical names across five router headers make instance mixups easy; lack of comments or enums means intent must come from external docs or calling code. Study note: the only substantive difference versus MME2-5 is the base window (`0x180100`), so these headers are best read as per-instance instantiations of one hardware template.
