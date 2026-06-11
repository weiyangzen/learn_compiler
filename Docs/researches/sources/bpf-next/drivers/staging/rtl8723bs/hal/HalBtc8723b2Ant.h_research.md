# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b2Ant.h

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b2Ant.h`
- Purpose: declares the 8723B 2-antenna coexistence interface, profile/status enums, BT info bit definitions, and per-chip coexistence state structs.
- Important symbols/config: BT info bit masks (`BT_INFO_8723B_2ANT_B_*`), RSSI tolerance `BTC_RSSI_COEX_THRESH_TOL_8723B_2ANT`, coexistence algorithm enums (`BT_8723B_2ANT_COEX_ALGO_*`), DM/state carriers `struct coex_dm_8723b_2ant` and `struct coex_sta_8723b_2ant`.
- Dependencies: depends on `struct btc_coexist` from `HalBtcOutSrc.h`; function prototypes are consumed by `hal_btcoex.c` and implemented in `HalBtc8723b2Ant.c`.
- Integration role: this is the ABI between generic coexistence dispatch and the 8723B 2-antenna policy implementation.
- Risks: structs are state-heavy and tightly coupled to implementation order; many fields are firmware/register shadow copies with no encapsulation; enum values are part of control flow and should stay stable.
- Study notes: `coex_dm_8723b_2ant` tracks commanded settings and hysteresis, while `coex_sta_8723b_2ant` tracks observed BT/Wi-Fi state.
