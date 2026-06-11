# Research: sources/bpf-next/include/linux/qed/qed_ll2_if.h

Source group: `group-003804-a078b0bd23d5`
Grouped report: `Docs/researches/groups/group-003804-a078b0bd23d5_research.md`

## `sources/bpf-next/include/linux/qed/qed_ll2_if.h`
Interface for the “Light L2” path used by multiple protocols for packet send/receive outside the normal Ethernet netdev fast path. Important symbols are the LL2 connection types/modes, callback types, `qed_ll2_acquire_data`, `qed_ll2_tx_pkt_info`, stats, and the `qed_ll2_ops` vtable with `start`, `stop`, `start_xmit`, and callback registration. Dependencies include `qed_if.h` and kernel networking types like `sk_buff`; integration role is as a reusable packet transport service for FCoE, TCP ULP, RoCE, iWARP, and OOO handling. Risks include callback ownership/lifetime, buffer posting discipline, and mode-specific semantics such as secondary queues, GSI enablement, and fragment mapping assumptions.
