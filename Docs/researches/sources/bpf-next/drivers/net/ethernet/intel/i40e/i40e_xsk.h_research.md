# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_xsk.h

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_xsk.h`
- Purpose: AF_XDP public interface for `i40e`.
- Important symbols: `PKTS_PER_BATCH` tuning constant; prototypes for queue-pair toggling, XSK pool setup, zero-copy Rx allocation/cleaning, XDP Tx cleaning, wakeup, and Rx buffer ring reallocation.
- Dependencies/config: only includes `<linux/types.h>` and forward-declares ring/VSI/netdev/XSK types, keeping callers decoupled from AF_XDP internals.
- Integration role: exposes the AF_XDP hooks consumed by the broader `i40e` Rx/Tx and netdev paths.
- Risks: `PKTS_PER_BATCH` is explicitly empirical and tied to unrolled code generation, so performance-sensitive changes here should be benchmarked rather than reasoned about abstractly.
- Study notes: use this as the map of which AF_XDP operations the rest of the driver can invoke.
