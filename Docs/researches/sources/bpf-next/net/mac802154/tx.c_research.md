# Research: sources/bpf-next/net/mac802154/tx.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/tx.c`
- Purpose: transmit path, synchronous fallback worker, MLME transmission helpers, and queue synchronization/holding semantics.
- Important symbols: `ieee802154_tx`, `ieee802154_subif_start_xmit`, `ieee802154_mlme_tx[_locked]`, `ieee802154_sync_queue`, `ieee802154_monitor_start_xmit`.
- Dependencies: CRC-CCITT, LLSEC encryptor, driver ops async/sync xmit, queue helpers in `util.c`.
- Integration role: normal data TX goes through LLSEC then device xmit; MLME commands/beacons use locked helper paths that stop/sync the queue.
- Risks: comment notes same header/security vs encrypted payload visibility issue as RX; queue-state assumptions are enforced with WARNs, so ordering bugs may become hard-to-debug stalls.
- Study notes: if hardware omits FCS support, software appends it; async driver path updates stats immediately, sync path does so in worker after success.
