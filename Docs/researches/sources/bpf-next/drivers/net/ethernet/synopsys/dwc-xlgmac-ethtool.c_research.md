# Research: sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-ethtool.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-ethtool.c`
Implements ethtool support for driver metadata, debug level, queue counts, coalescing, and a large stats table backed by `pdata->stats` plus MMC reads. It integrates userspace observability/configuration cleanly; study the offset-based stats table because correctness depends entirely on `struct xlgmac_pdata` layout matching the hard-coded offsets.
