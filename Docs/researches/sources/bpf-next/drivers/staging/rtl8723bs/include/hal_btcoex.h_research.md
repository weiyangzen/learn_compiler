# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_btcoex.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_btcoex.h`
- Purpose: public BT coexistence API and small local coexistence state struct.
- Important symbols: `struct bt_coexist`, notification hooks like `hal_btcoex_ScanNotify`, `hal_btcoex_ConnectNotify`, `hal_btcoex_IQKNotify`, and policy queries like `hal_btcoex_GetRaMask`.
- Dependencies/integration: many HAL init/power/rate-control paths call into this API, so coexistence is a first-class policy dependency.
- Risks/study notes: implementation is external to this prompt, so many behavior decisions in the visible code are effectively delegated to an unseen subsystem.
