# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.5.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.5.c`
- Purpose: IPA v4.5 register map.
- Important symbols/config: removes `FILT_ROUT_HASH_EN` seen in v4.2, keeps `FILT_ROUT_HASH_FLUSH`; adds more resource-group registers (`SRC/DST *_45_*`); endpoint header fields now include MSB extensions; combined endpoint filter/router hash config returns; richer clock/global config bits include `FULL_FLUSH_WAIT_RS_CLOSURE_EN`.
- Integration: exported as `ipa_regs_v4_5`; clearly part of the later v4 family used by hash-capable hardware.
- Risks/study note: compare with v4.2 to see why driver code uses version predicates instead of assuming a monotonic register superset.
