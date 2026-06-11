# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_ethtool.h

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnge/bnge_ethtool.h`
- Tiny header exporting only `bnge_set_ethtool_ops()` for the BNGE netdev setup path.
- Integration role is to keep ethtool registration separate from the larger netdev implementation.
- Study note: the small surface area suggests most ethtool state is expected to live in `struct bnge_net`/`struct bnge_dev`, not in private ethtool-only types.
