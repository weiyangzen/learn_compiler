# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_fdir.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_fdir.c`
- Flow Director implementation for TXGBE, covering signature hash computation, perfect-filter hashing/programming, filter mask setup, ATR sampling from outgoing TCP traffic, and filter restore/cleanup.
- Important symbols: `txgbe_atr_compute_perfect_hash`, `txgbe_atr`, `txgbe_fdir_set_input_mask`, `txgbe_fdir_write_perfect_filter`, `txgbe_configure_fdir`, plus the unrolled hash macros.
- Depends on TXGBE-specific register macros from `txgbe_type.h`, common packet-type decode/helpers from `libwx`, and `struct txgbe` filter lists/locks managed in `txgbe_main.c`.
- Risks/study notes: only one mask can exist for all perfect filters; IPv6 perfect-filter programming is explicitly incomplete despite some flow-type handling; ATR is TCP-only and samples on SYN or periodic packets, so filter learning is opportunistic rather than exhaustive.
