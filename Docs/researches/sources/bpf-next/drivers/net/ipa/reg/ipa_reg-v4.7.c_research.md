# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.7.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.7.c`
- Purpose: IPA v4.7 map, very close to v4.5 with a few added capability bits.
- Important symbols/config: `CLKON_CFG` adds `DRBIP`; otherwise mostly tracks v4.5 field layouts, resource-group coverage, and endpoint programming model.
- Integration: exported as `ipa_regs_v4_7`.
- Risks/study note: this file shows the maintenance burden of per-version duplication; small deltas are easy to overlook during future edits.
