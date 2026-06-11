# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v5.5.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v5.5.c`
- Purpose: IPA v5.5 map, evolving the v5.x family.
- Important symbols/config: global offsets shift again (`COMP_CFG` at `0x48`, `CLKON_CFG` at `0x50`); `QTIME_TIMESTAMP_CFG` drops DPL timestamp controls; `ENDP_INIT_CFG` adds `PIPE_REPLICATE_EN`; `ENDP_INIT_MODE` no longer exposes `PIPE_REPLICATION_EN`; `ENDP_INIT_AGGR` adds `AGGR_COAL_L2`; split cache config registers remain.
- Integration: exported as `ipa_regs_v5_5`; represents another nontrivial v5.x delta despite shared overall structure with v5.0.
- Risks/study note: v5.x is not a single stable register ABI. The replicate-control move from mode to cfg is an especially easy regression point.
