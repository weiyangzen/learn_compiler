# Research: sources/bpf-next/net/mac802154/util.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/util.c`
- Purpose: queue stop/wake primitives, TX completion/error handling, and device stop helper.
- Important symbols: `ieee802154_hold_queue`, `ieee802154_release_queue`, `ieee802154_disable_queue`, `ieee802154_xmit_complete`, `ieee802154_xmit_error`, `ieee802154_stop_device`.
- Dependencies: RCU iteration over interfaces, netif queue APIs, hrtimer for IFS delays, driver stop op.
- Integration role: central queue discipline shared by data TX and MLME operations; completion callbacks from drivers land here.
- Risks: queue hold count (`hold_txs`) and ongoing TX accounting must stay balanced; otherwise interfaces can remain stopped indefinitely.
- Study notes: `ifs_handling` determines whether completion releases the queue immediately or after SIFS/LIFS timer expiry.
