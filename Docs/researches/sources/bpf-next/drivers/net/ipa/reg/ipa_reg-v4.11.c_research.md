# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.11.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.11.c`
- Purpose: IPA v4.11 register map, a feature-rich late-v4 layout.
- Important symbols/config: `COMP_CFG` and `CLKON_CFG` grow many ordering/cache/global-control bits; `QSB_MAX_READS` adds beat-count fields; `QTIME_TIMESTAMP_CFG`, timer divider/granularity registers appear; endpoint header/mode/aggr/timer fields are widened/repartitioned; `ENDP_STATUS` changes semantics (`STATUS_PKT_SUPPRESS`); combined filter/router hash config remains present.
- Integration: exported as `ipa_regs_v4_11`; supports both global tuning and more expressive endpoint formatting/aggregation controls.
- Risks/study note: several offsets move versus early v4 (`IPA_IRQ_*` now at `0x4008 + 0x1000*EE`), so register families cannot be mixed-and-matched across minor versions.
