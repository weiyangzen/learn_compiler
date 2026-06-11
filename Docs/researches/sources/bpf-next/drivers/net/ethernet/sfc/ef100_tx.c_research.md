# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_tx.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_tx.c`
- Purpose: EF100 TX datapath implementation, including queue init, descriptor construction, TSOv3 support, representor egress override descriptors, TX completion handling, and enqueue/backpressure logic.
- Key symbols: `ef100_tx_probe()` allocates descriptor memory with one extra slot; `ef100_tx_init()` binds Linux TX queue and sets `tso_version = 3`; `ef100_tx_can_tso()` validates hardware TSO limits and reserves a TSO descriptor buffer; `ef100_make_send_desc()` / `ef100_make_tso_desc()` encode EF100 send/TSO descriptors; `ef100_tx_make_descriptors()` writes prefix/send/seg descriptors; `__ef100_enqueue_skb()` is the main enqueue path.
- Dependencies: uses skb/GSO helpers, DMA mapping helpers from `tx_common.h`, EF100 register/descriptor macros, Linux BQL APIs, and representor metadata from `ef100_rep.h`.
- Integration role: exposed through `ef100_tx.h`, selected by `efx_enqueue_skb()` indirect call in `efx.h`, and completed by `ef100_ev_tx()` from the event path.
- Risks: descriptor sequencing is subtle, especially when mixing representor prefix descriptors, raw/XDP sends, and TSO; checksum adjustment in `ef100_make_tso_desc()` mutates the TCP checksum field before hardware segmentation; queue-stop logic intentionally drops representor traffic rather than backpressuring it.
- Study notes: follow enqueue in this order: TSO eligibility -> optional representor prefix reservation -> DMA map -> descriptor materialization -> BQL/doorbell push. Memory barriers (`wmb`, `smp_mb`) are correctness-critical around `write_count` and doorbells.
