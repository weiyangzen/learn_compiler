# Research: sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.9.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/ipa_reg-v4.9.c`
- Purpose: IPA v4.9 register map.
- Important symbols/config: `COMP_CFG` changes the `ATOMIC_FETCHER_ARB_LOCK_DIS` field width/position and adds cache/dynamic-asize related bits; endpoint header loses `HDR_A5_MUX` compared with some older layouts; mode gains `DRBIP_ACL_ENABLE`.
- Integration: exported as `ipa_regs_v4_9`; paired with the richer late-v4 GSI maps.
- Risks/study note: even when offsets remain stable, semantics of individual bits keep shifting. This is where generic field-ID abstraction pays off most.
