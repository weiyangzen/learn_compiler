# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp.h`
- Purpose: central public declarations for NFP core access layers. It exposes HWINFO readers/lookups, low-level NSP config/identify/sensor functions, and resource-acquisition APIs plus well-known resource-name strings (`"nfp.info"`, `"arm.diag"`, `"mac.stat"`, etc.).
- Integration/risk/study notes: higher-level driver code uses this header as the narrow interface to firmware resources and management services. Study it as an index of subsystems rather than an implementation file: HWINFO, NSP, and resource tables are the three major control-plane dependencies.
