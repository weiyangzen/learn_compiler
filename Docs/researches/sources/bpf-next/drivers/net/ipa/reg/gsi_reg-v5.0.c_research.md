# Research: sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v5.0.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v5.0.c`
- Purpose: major GSI v5.0 register map revision.
- Important symbols/config: AP EE block spacing changes to `0x12000`; channel/event context field widths expand (`CHTYPE_PROTOCOL` 7 bits, `CHID`/`EV_EE` repositioned, `CH_ERINDEX` moves into `CH_C_CNTXT_1`); `CH_C_QOS` adds `LOW_LATENCY_EN`; `GENERIC_CMD` widens `GENERIC_CHID/EE` and keeps `GENERIC_PARAMS`; `HW_PARAM_4` appears; IRQ register offsets reorder.
- Integration: exported as `gsi_regs_v5_0`; pairs with IPA v5.x register-map changes and the table/cache split seen in `ipa_table.c`.
- Risks/study note: this is a new GSI layout family. Any code doing manual bit packing outside `reg_encode()` would be especially fragile here.
