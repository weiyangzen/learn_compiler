# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_repr.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_repr.h`
- Purpose: representor type definitions. It declares `struct nfp_reprs`, per-CPU host-hit stats, `struct nfp_repr`, representor type enum, and the public lifecycle/accessor APIs.
- Integration/risk/study notes: this header is the small ownership/ABI boundary for representor management. Study `reprs[] __counted_by(num_reprs)` and the distinction between physical-port, PF, and VF representors, since later code uses that to decide stats source, naming, and cleanup behavior.
