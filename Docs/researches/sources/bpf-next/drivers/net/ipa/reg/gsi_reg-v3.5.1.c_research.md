# Research: sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v3.5.1.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v3.5.1.c`
- Purpose: GSI v3.5.1 register map, very close to v3.1 but with added capability description.
- Important symbols/config: main visible delta is `HW_PARAM_2`/`reg_hw_param_2_fmask[]`, exposing IRAM size, channel/event counts per EE, and GSI logic capability bits. Exported as `gsi_regs_v3_5_1`.
- Integration: consumers can query hardware capabilities through the generic register layer without hardcoding version-specific bit positions.
- Risks/study note: because the rest of the map stays mostly stable, `HW_PARAM_2` is the field most likely to gate feature probing in newer setup paths.
