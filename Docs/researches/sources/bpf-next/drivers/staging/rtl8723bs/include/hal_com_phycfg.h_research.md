# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_phycfg.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_com_phycfg.h`
- Purpose: PHY/Tx-power shared definitions and function prototypes.
- Important symbols: `enum rate_section`, `struct bb_register_def`, Tx-power-by-rate/limit APIs, `PHY_GetTxPowerTrackingOffset`, `Hal_ChannelPlanToRegulation`.
- Dependencies/integration: used by PHY/RF config and by power-limit logic in `rtl8723b_phycfg.c`.
- Risks/study notes: this header exposes the dense Tx-power table model; most rate/power behavior is table-driven, so correctness depends on consistent dimensions and matching header-file data loaders.
