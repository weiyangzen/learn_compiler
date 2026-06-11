# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000/nfp_xpb.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000/nfp_xpb.h`
- Purpose: NFP6000 XPB address-construction macros. It provides overlay/island/device address composition helpers used to form XPB register addresses from island/slave/device IDs.
- Integration/risk/study notes: this is a compact hardware-addressing header that supports register-access code elsewhere, especially anything dealing with XPB CSR reads. Study it alongside `NFP_CPP_TARGET_ISLAND_XPB` and the debug-dump XPB path to understand how logical island/device IDs become physical register offsets.
