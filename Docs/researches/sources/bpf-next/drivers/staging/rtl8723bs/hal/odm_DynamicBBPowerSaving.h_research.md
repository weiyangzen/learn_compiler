# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DynamicBBPowerSaving.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DynamicBBPowerSaving.h`
Header for BB power-saving state. It defines `struct ps_t`, the `dm_RF_Saving` alias, and prototypes. Integration role: minimal interface for the power-saving module. Study note: `ps_t` caches raw register values, so lifetime must match the associated hardware context.
