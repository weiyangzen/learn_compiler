# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_xdp.h

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_xdp.h`
- Purpose: XDP constants, small policy helpers, exported declarations, and the inline XDP execution path.
- Important symbols: `ENA_XDP_MAX_MTU`, `ENA_IS_XDP_INDEX`, `ENA_XDP_ACTIONS`, `ena_xdp_allowed()`, and especially `ena_xdp_execute()` which runs the BPF program and maps verdicts to ENA-local actions/stat counters.
- Dependencies: includes `ena_netdev.h` and `<linux/bpf_trace.h>`; relies on XDP core helpers and ENA TX helpers.
- Integration role: defines the contract between RX datapath code in `ena_netdev.c` and XDP queue/program management in `ena_xdp.c`.
- Risks: inline execution path updates stats and may transmit/redirect immediately; incorrect verdict mapping would affect ownership and DMA/page reuse; MTU and queue-count checks are policy gates for program attach.
- Study notes: `ena_xdp_execute()` is the most important piece here because it codifies how ENA interprets kernel XDP verdicts and where statistics are charged.
