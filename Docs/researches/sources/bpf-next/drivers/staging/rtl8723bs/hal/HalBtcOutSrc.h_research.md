# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtcOutSrc.h

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalBtcOutSrc.h`
- Purpose: generic coexistence framework header. It defines callback types, cross-layer get/set IDs, shared board/link/state structs, and the main `struct btc_coexist`.
- Important symbols/config: execution flags `NORMAL_EXEC`/`FORCE_EXEC`; antenna placement constants; `BTC_GET_*` and `BTC_SET_*` enums used as the coexistence control API; callback typedefs for BB/RF/MAC/H2C/BT register access; `struct btc_coexist` function table and persistent state.
- Dependencies: consumed by both coexistence policy code (`HalBtc8723b2Ant.c`) and adapter glue (`hal_btcoex.c`); also references external types like `enum rt_media_status`.
- Integration role: central interface boundary between chip-specific coexistence logic and the rest of the driver.
- Risks: enum-based RPC style is brittle and not type-safe; many operations depend on caller/callee agreeing on payload type in `void *`; `GLBtCoexist` is global shared state.
- Study notes: understand `BTC_GET_*`/`BTC_SET_*` first; almost every coexistence decision path is expressed through those IDs.
