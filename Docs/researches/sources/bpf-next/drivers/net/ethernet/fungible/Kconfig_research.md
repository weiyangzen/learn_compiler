# Research: sources/bpf-next/drivers/net/ethernet/fungible/Kconfig

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/Kconfig`
- Purpose: top-level Kconfig entry for Fungible NIC support.
- Important symbols/config: `NET_VENDOR_FUNGIBLE` is the vendor gate; `FUN_CORE` is the common service layer and selects `SBITMAP`; `funeth/Kconfig` is sourced beneath it.
- Dependencies/integration: controls whether the Fungible subtree participates in build configuration.
- Risks/study notes: no logic beyond menu plumbing; real feature gating happens in `FUN_CORE` and `FUN_ETH`.
