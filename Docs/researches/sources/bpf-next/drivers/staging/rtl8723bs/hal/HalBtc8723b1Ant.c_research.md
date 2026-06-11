# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b1Ant.c

Source group: `group-003345-23e865ec4fcd`
Grouped report: `Docs/researches/groups/group-003345-23e865ec4fcd_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b1Ant.c`
- Purpose: one-antenna Bluetooth/Wi-Fi coexistence policy engine for RTL8723B. It monitors both radios, chooses a coexistence algorithm, programs antenna path/PTA tables/PS-TDMA/H2C commands, and reacts to power, scan, connect, and BT-info events.
- Important symbols: global state `GLCoexDm8723b1Ant`/`GLCoexSta8723b1Ant`; control helpers like `halbtc8723b1ant_UpdateRaMask()`, `halbtc8723b1ant_LimitedTx/Rx()`, `halbtc8723b1ant_CoexTableWithType()`, `halbtc8723b1ant_SetAntPath()`, `halbtc8723b1ant_PsTdma()`, `halbtc8723b1ant_PowerSaveState()`; decision routines `halbtc8723b1ant_ActionAlgorithm()`, `halbtc8723b1ant_RunCoexistMechanism()`; exported notification entrypoints `EXhalbtc8723b1ant_*`.
- Dependencies/config: driven through the `btc_coexist` callback table (`fBtcGet`, `fBtcSet`, `fBtcWrite*`, `fBtcFillH2c`, RF/BT register access). Depends on many BT/Wi-Fi status enums/macros from the companion header and on firmware H2C command IDs/register addresses embedded as literals.
- Integration role: runtime coexistence controller sitting above MAC/firmware knobs. It translates observed traffic/profile state into concrete hardware actions such as changing retry limits, AMPDU timing, antenna routing, aggregate buffer policy, and PS-TDMA schedules.
- Risks: very high coupling and many magic numbers. File-scope singleton DM/STA state means behavior is effectively global, not obviously per-device. Decision logic is distributed across many helpers and static counters, making regression reasoning hard. The coexistence table, PS-TDMA “type” values, and H2C/register encodings are opaque unless cross-referenced with vendor docs.
- Study notes: read in layers: 1. monitoring (`MonitorBtCtr`, `MonitorWiFiCtr`, `BtInfoNotify`), 2. algorithm selection (`UpdateBtLinkInfo`, `ActionAlgorithm`), 3. actuators (`SetAntPath`, `PsTdma`, `CoexTable`, `LimitedTx/Rx`), 4. event entrypoints (`ScanNotify`, `ConnectNotify`, `Periodical`). The practical policy center is `halbtc8723b1ant_RunCoexistMechanism()`.
