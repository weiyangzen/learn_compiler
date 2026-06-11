# Research: sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v4.0.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v4.0.c`
- Purpose: GSI v4.0 register map.
- Important symbols/config: notable delta from v3.5.1 is `CH_C_QOS` gaining `USE_ESCAPE_BUF_ONLY`; `HW_PARAM_2` also expands with SDMA-related fields (`GSI_USE_SDMA`, burst/iovec sizing).
- Integration: export `gsi_regs_v4_0`; same generic indexing model as earlier versions.
- Risks/study note: even small field additions matter because shared enum field ids must map sensibly across versions; callers must tolerate absent/zeroed fields on older maps.
