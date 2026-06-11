# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_phc.h

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_phc.h`
- Purpose: PHC state definition and public ENA PHC function declarations.
- Important symbols: `struct ena_phc_info` holding `ptp_clock_info`, registered `ptp_clock`, backpointer to adapter, spinlock, and enable flag.
- Dependencies: includes `<linux/ptp_clock_kernel.h>` and relies on `struct ena_adapter` being visible to users through broader ENA includes.
- Integration role: shared interface between PHC implementation, netdev init/reset paths, ethtool timestamp reporting, and devlink-controlled enablement.
- Risks: very small surface; correctness hinges on callers respecting allocation/init ordering.
- Study notes: pair this with `ena_phc.c` and `ena_ethtool.c:get_ts_info` to see the full PHC exposure path.
