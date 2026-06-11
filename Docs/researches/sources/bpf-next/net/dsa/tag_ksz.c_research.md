# Research: sources/bpf-next/net/dsa/tag_ksz.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_ksz.c`
Purpose: consolidated DSA tagger for several Microchip switch families (`ksz8795`, `ksz9477`, `ksz9893`, `lan937x`), including tail tags, optional PTP timestamp trailers, and deferred TX for hardware timestamp workflows.

Important symbols/configuration: `struct ksz_tagger_private` stores exported `ksz_tagger_data`, hardware-timestamp enable state, and a `kthread_worker`; `ksz_connect()/ksz_disconnect()` allocate that worker and expose callbacks to the switch driver. Family-specific TX/RX functions differ in tag size/encoding, but share `ksz_common_rcv()`, `ksz_xmit_timestamp()`, `ksz_rcv_timestamp()`, and `ksz_defer_xmit()`.

Dependencies/integration: tightly coupled to `<linux/dsa/ksz_common.h>` and SKB control-block data/macros (`KSZ_SKB_CB`), PTP helpers, per-switch `tagger_data`, and deferred worker callbacks supplied by the switch driver. Registration exports four `dsa_device_ops` in one module.

Risks: timestamp logic modifies/corrects PTP packets and depends on external switch-driver callbacks; deferred TX returns `NULL` intentionally once work is queued, so caller semantics matter; different families reuse some RX paths (`ksz9477_rcv` for `ksz9893` and `lan937x`), meaning trailer compatibility assumptions are important.

Study notes: this is one of the richer tagger implementations in the subset. Follow the data flow across `KSZ_SKB_CB`, worker queuing, and per-family tail-tag formats.
