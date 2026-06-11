# Research: sources/bpf-next/drivers/net/wireless/ath/main.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/main.c`
- Purpose: Small shared ATH support module: RX skb allocation, beacon ownership check, structured logging, and bus-type string table.
- Important symbols: `ath_rxbuf_alloc()`, `ath_is_mybeacon()`, `ath_printk()`, `ath_bus_type_strings`.
- Dependencies/config: `ath.h`, tracepoint hook `trace_ath_log()`.
- Integration role: Utility layer reused by multiple ATH drivers; `carl9170/rx.c` directly uses `ath_is_mybeacon()`.
- Risks: `ath_rxbuf_alloc()` may over-allocate because kernel skb allocator can round up beyond requested size; code comments call this out.
- Study notes: Logging routes to both printk and tracepoints when a `wiphy` exists.
