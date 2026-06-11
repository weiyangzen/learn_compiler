# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_netdev.h

Source group: `group-002636-797f109a21f4`
Grouped report: `Docs/researches/groups/group-002636-797f109a21f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_netdev.h`
- Purpose: public prototypes for EF100 netdev helpers and shared transmit entrypoint.
- Important symbols/configuration: declares `__ef100_hard_start_xmit()`, `ef100_netdev_event()`, `ef100_probe_netdev()`, and `ef100_remove_netdev()`.
- Dependencies: includes `linux/netdevice.h` and `ef100_rep.h` because representor TX can reuse the shared transmit path.
- Integration role: allows NIC/representor/SR-IOV code to invoke the netdev layer without circular implementation coupling.
- Risks: none in-file; main caution is that `__ef100_hard_start_xmit()` is a shared internal contract between PF netdev and representors.
- Study notes: use this header as the map of cross-file entrypoints into EF100 netdev code.
