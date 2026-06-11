# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme3_rtr_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme3_rtr_regs.h`
Same auto-generated router register map as `mme2_rtr_regs.h`, but for `MME3_RTR`. The same functional clusters appear: HBW/LBW arbitration and max grants, credit caps, debug arbitration, split/timeout tuning, HBW/LBW range hit/mask/base programming, regulator result registers, and scrambler controls.

Its practical dependency is on code that writes these raw offsets against the MME3 MMIO aperture; field encoding must come from companion masks or device knowledge. Integration role is per-instance routing configuration for another MME engine. Risks mirror MME2: no field-level meaning in this file, strong chance of programming the wrong instance if headers are mixed, and the repeated `WPLIT_WR_TST_TOLEN` typo suggests generation artifacts. Study note: addresses are the same pattern as MME2 with a higher base (`0xC0100`), which implies a regular per-instance address stride.
