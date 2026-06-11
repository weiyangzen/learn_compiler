# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/dm.h

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/dm.h`
- Purpose: declarations and thresholds for dynamic management features.
- Important symbols/configuration: disable flags (`HAL_DM_DIG_DISABLE`, `HAL_DM_HIPWR_DISABLE`), RSSI/false-alarm thresholds, dynamic TX power levels (`TXHIGHPWRLEVEL_*`), near-field thresholds (`TX_POWER_NEAR_FIELD_THRESH_LVL2/LVL1`), and function prototypes for common/chip-specific DM hooks.
- Dependencies: shared DM code outside this subset provides most declared functions.
- Integration role: central constants for runtime tuning decisions in `dm.c`, `hw.c`, and shared DM code.
- Risks: many declarations are not implemented in this subset, so this header spans broader rtl8192c DM behavior than can be inspected here.
- Study notes: the TX power threshold constants are the only ones directly exercised in visible code.
