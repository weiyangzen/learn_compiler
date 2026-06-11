# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep_xdp.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_xdp.c`
- Purpose: small control-plane shim for attaching an XDP program and enabling/disabling AF_XDP pools.
- Important symbols: `tsnep_xdp_setup_prog()` swaps `adapter->xdp_prog`; `tsnep_xdp_setup_pool()` dispatches to pool enable/disable; `tsnep_xdp_enable_pool()` validates queue pairing and DMA-maps the pool.
- Dependencies: depends on the queue/ring reconfiguration helpers implemented in `tsnep_main.c` (`tsnep_enable_xsk`, `tsnep_disable_xsk`) and AF_XDP DMA-map helpers.
- Integration role: wired into `.ndo_bpf` through `tsnep_netdev_bpf()` in the main file.
- Risks/study notes: queue IDs must be valid for both RX and TX, and only symmetric TX/RX queue pairs are accepted for XSK. Program replacement is lockless via `xchg()` and reference-counted via `bpf_prog_put()`.
