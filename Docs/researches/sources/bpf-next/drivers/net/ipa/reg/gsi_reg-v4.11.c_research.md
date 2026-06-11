# Research: sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v4.11.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v4.11.c`
- Purpose: GSI v4.11 register map with larger layout changes.
- Important symbols/config: register blocks move from `0x1c000/0x1d000/...` style to `0x0f000/0x10000/...`; `CH_C_CNTXT_0` gains `CHTYPE_PROTOCOL_MSB`; `CH_R_LENGTH`/`R_LENGTH` widen to 20 bits; `CH_C_QOS` becomes much richer (`PREFETCH_MODE`, `EMPTY_LVL_THRSHOLD`, `DB_IN_BYTES`); `GENERIC_CMD` gains `GENERIC_PARAMS`; `HW_PARAM_2` adds `GSI_USE_RD_WR_ENG` and `GSI_USE_INTER_EE`.
- Integration: exported as `gsi_regs_v4_11`, likely for late v4 platforms needing expanded protocol IDs and deeper queue tuning.
- Risks/study note: this is the first obvious “layout family” change inside GSI maps; code that assumes older offsets or field widths would break hard.
