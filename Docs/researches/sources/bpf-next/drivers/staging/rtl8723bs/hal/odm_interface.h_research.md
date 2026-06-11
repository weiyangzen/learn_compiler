# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_interface.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_interface.h`
Macro indirection layer that maps generic `ODM_REG(name)` / `ODM_BIT(name)` references onto the 11n-specific definitions. Important macros are `_reg_11N`, `_bit_11N`, `ODM_REG`, and `ODM_BIT`. Integration role: keeps ODM code generic-ish while binding this build to 11n register definitions.
