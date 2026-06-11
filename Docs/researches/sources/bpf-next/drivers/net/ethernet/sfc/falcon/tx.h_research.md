# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/tx.h

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/tx.h`
Minimal TX-internal header declaring helper entrypoints not implemented in this subset: `ef4_tx_limit_len` and `ef4_enqueue_skb_tso`. Its role is to separate generic TX path code from NIC-specific length-limiting and TSO support that live elsewhere. Study note: `tx.c` in this subset uses `nic_type->tx_limit_len` directly and warns on GSO, so this header mostly signals extension points beyond the visible code. Risk is contextual: without the other implementation files, the declared API surface is wider than what this subset exercises.
