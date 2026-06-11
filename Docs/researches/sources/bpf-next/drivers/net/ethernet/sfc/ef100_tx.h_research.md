# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_tx.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_tx.h`
- Purpose: EF100 TX public interface.
- Key symbols: declares probe/init/write helpers, `ef100_ev_tx()`, `ef100_enqueue_skb()`, `__ef100_enqueue_skb()`, and `ef100_tx_max_skb_descs()`.
- Dependencies: includes `net_driver.h` and `ef100_rep.h`.
- Integration role: imported by `efx.h` so generic TX code can indirect-call EF100 implementations.
- Risks: `ef100_tx_max_skb_descs()` is declared here but implemented elsewhere in the larger driver; queue sizing macros in `efx.h` depend on it.
- Study notes: this header defines the contract between generic queue management and EF100’s custom descriptor format.
