# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v3.5.1.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v3.5.1.c`
- Purpose: IPA v3.5.1 map with added feature/config registers over v3.1.
- Important symbols/config: `CLKON_CFG` gains extra clock bits; `COUNTER_CFG` drops `EOT_COAL_GRANULARITY`; new globals appear: `IPA_TX_CFG`, `FLAVOR_0`, `IDLE_INDICATION_CFG`. Resource-group field widths shrink to 6-bit min/max values, and endpoint resource-group field width changes (`ENDP_RSRC_GRP` now 2 bits).
- Integration: exported as `ipa_regs_v3_5_1`; visible expansion suggests runtime feature probing via new flavor/config registers.
- Risks/study note: same logical register ids can represent different field widths across versions, so callers should always use `reg_field_max()`/`reg_encode()` rather than hardcoded masks.
