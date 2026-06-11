# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_xdp.h

Source group: `group-002518-4dada6fe5775`
Grouped report: `Docs/researches/groups/group-002518-4dada6fe5775_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_xdp.h`
- Purpose: minimal XDP interface for `igc`.
- Important symbols: prototypes for `igc_xdp_set_prog`, `igc_xdp_setup_pool`, and inline `igc_xdp_is_enabled`.
- Dependencies: `struct igc_adapter`, `struct bpf_prog`, `struct xsk_buff_pool`.
- Integration role: exposes the control hooks used by the rest of the driver and standardizes the simple “enabled iff `adapter->xdp_prog` is non-NULL” test.
- Risks: very thin wrapper, so semantic drift between this inline check and actual queue/ring state would be easy to introduce elsewhere.
- Study notes: mainly useful as the header boundary; most behavior lives in `igc_xdp.c`.
