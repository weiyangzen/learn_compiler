# Research: sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v4.9.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v4.9.c`
- Purpose: GSI v4.9 register map.
- Important symbols/config: largely aligned with v4.5, but `CH_R_LENGTH` widens to 20 bits and `CH_C_QOS` adds `DB_IN_BYTES`, matching some later behavior while `GENERIC_CMD` still lacks params.
- Integration: exported as `gsi_regs_v4_9`.
- Risks/study note: another example that field evolution is incremental; version checks need to be exact rather than assuming “all v4.5+”.
