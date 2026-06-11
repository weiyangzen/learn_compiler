# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_rx_filter.h

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_rx_filter.h`
- Purpose: defines the in-memory Rx filter model and public filter-management API for the Ionic driver.
- Important symbols: `enum ionic_filter_state` (`SYNCED`, `NEW`, `OLD`), `struct ionic_rx_filter`, `struct ionic_rx_filters`, `IONIC_RX_FILTER_HASH_BITS/HLISTS`, and exported helpers for init/deinit/replay/sync/lookups.
- Dependencies: relies on `struct ionic_rx_filter_add_cmd`, `struct ionic_admin_ctx`, `struct ionic_lif`, and kernel `hlist`/spinlock types from included driver headers.
- Integration role: this header is the contract between filter-control code and the rest of the LIF code; the `cmd` copy inside each filter is the ABI-critical replay/delete payload.
- Risks: exposes raw hash-table sizing as fixed constants, so each `lif` allocates 1024 buckets for both `by_hash` and `by_id`; API surface is intentionally narrow and does not expose every helper defined in the `.c`.
- Study notes: `IONIC_RXQ_INDEX_ANY` hints this filter layer can describe steering state beyond simple MAC/VLAN admission, even though this file subset mostly exercises MAC/VLAN handling.
