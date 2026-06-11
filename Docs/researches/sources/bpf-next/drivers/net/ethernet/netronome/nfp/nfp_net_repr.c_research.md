# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_repr.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_repr.c`
- Purpose: representor netdev implementation for physical ports, PFs, and VFs. It provides TX forwarding by attaching `metadata_dst`, host-hit/per-CPU stats, MTU/open/stop handling delegated to the app, feature inheritance/fixup from the lower PF netdev, and representor lifecycle helpers for alloc/init/clean/resync.
- Integration/risk/study notes: depends on app callbacks, port objects, representor capability bits from `nn->tlv_caps.repr_cap`, and switch-facing stats read either from MAC stats or vNIC control BARs. Key risks are RCU/lifetime handling of representor arrays, feature mismatches with the lower device, and the representor stats model mixing offloaded switch counters with host-hit CPU counters.
