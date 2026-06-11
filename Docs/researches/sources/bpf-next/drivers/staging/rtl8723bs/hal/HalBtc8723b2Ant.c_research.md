# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b2Ant.c

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtc8723b2Ant.c`
- Purpose: full 8723B two-antenna Bluetooth/Wi-Fi coexistence policy engine. It translates Wi-Fi/BT state into register writes, H2C firmware commands, antenna routing, PS-TDMA slots, power backoff, AGC/DAC tuning, and coexistence tables.
- Important symbols/config: global singleton state `GLCoexDm8723b2Ant`/`GLCoexSta8723b2Ant`; RSSI hysteresis helpers `halbtc8723b2ant_BtRssiState` and `halbtc8723b2ant_WifiRssiState`; profile classifier `halbtc8723b2ant_ActionAlgorithm`; core action dispatcher `halbtc8723b2ant_RunCoexistMechanism`; many hard-coded H2C IDs (`0x60`..`0x6E`) and register addresses (`0x948`, `0x764`, `0x6c0`..`0x6cc`, RF `0x1e`, etc.).
- Dependencies: uses `struct btc_coexist` callbacks from `HalBtcOutSrc.h` for all hardware access (`fBtcGet/Set`, RF/BB/MAC I/O, BT reg writes, H2C). State enums/macros come from `HalBtc8723b2Ant.h` and `HalBtcOutSrc.h`.
- Integration role: this is the chip/antenna-specific implementation behind exported `EXhalbtc8723b2ant_*` entry points. `hal_btcoex.c` binds adapter services into `btc_coexist`, then routes lifecycle notifications here.
- Risks: behavior is largely table-driven by magic numbers with minimal comments; many branches depend on global mutable state and implicit firmware semantics; `halbtc8723b2ant_TdmaDurationAdjust` is especially stateful and hard to reason about; scan/link/roam exceptions can temporarily desync `curPsTdma` vs `psTdmaDuAdjType`; no locking is visible around globals.
- Study notes: read this in layers: exported notify functions -> `halbtc8723b2ant_RunCoexistMechanism` -> `ActionAlgorithm` -> per-profile `Action*` handlers -> low-level setters (`PsTdma`, `CoexTable`, `DecBtPwr`, `FwDacSwingLvl`, `SetAntPath`).
