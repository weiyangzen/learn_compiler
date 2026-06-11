# Research: sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v4.5.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v4.5.c`
- Purpose: GSI v4.5 register map, an intermediate step between v4.0 and v4.11.
- Important symbols/config: shares the newer base offsets seen in later v4.x, adds `CHTYPE_PROTOCOL_MSB`, richer `CH_C_QOS` prefetch/threshold fields, and expanded `HW_PARAM_2`, but still keeps narrower `CH_R_LENGTH` than v4.11 and no `GENERIC_PARAMS`.
- Integration: exported as `gsi_regs_v4_5`.
- Risks/study note: useful for tracking which changes are introduced in v4.5 versus only in v4.11; not all v4.x share one ABI.
