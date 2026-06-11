# Research: sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v3.1.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/reg/gsi_reg-v3.1.c`
- Purpose: GSI register map for IPA/GSI v3.1 hardware, exported as `gsi_regs_v3_1`.
- Important symbols/config: defines channel context (`CH_C_CNTXT_*`), event context (`EV_CH_E_CNTXT_*`), doorbells, command registers, IRQ status/mask/clear registers, `ERROR_LOG`, and `CNTXT_SCRATCH_0`. Field masks reflect older layouts: e.g. `CH_R_LENGTH` is 16 bits, `GENERIC_CMD` has no params field.
- Dependencies/integration: depends on `gsi_reg.h` enum ids, `GSI_EE_AP` offsets, and generic `reg.h` macros. Runtime GSI code can select this table based on `enum ipa_version`.
- Risks/study note: many offsets are AP-EE-relative expressions; any mismatch between `GSI_EE_AP` semantics and hardware documentation would skew the whole map. Compare against later versions to spot widening fields and moved register blocks.
