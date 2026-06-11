# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_xsk.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_xsk.h`
- Purpose: small AF_XDP helper header. It exposes queue-space helpers, XSK-pool presence checks, and the public APIs for RX buffer cleanup, freelist fill, pool setup, and wakeup.
- Integration/risk/study notes: the inline helpers encode ring-full/space semantics used by XSK code paths; incorrect assumptions here would break producer/consumer accounting. It is also the only visible place where “XSK active” is defined as `xdp_prog && xsk_pools[qid]`.
