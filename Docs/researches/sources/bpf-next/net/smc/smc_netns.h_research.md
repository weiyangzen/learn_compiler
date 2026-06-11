# Research: sources/bpf-next/net/smc/smc_netns.h

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_netns.h`
Purpose: defines SMC per-network-namespace private data.

Important symbols/config:
- Global namespace key `smc_net_id`.
- `struct smc_net` contains `smc_pnettable` and `smc_pnetids_ndev`.

Dependencies/integration:
- This is the netns anchor for pnet configuration used elsewhere, though this subset only exposes the type.

Risks:
- No lifecycle code is shown here, so consumers must rely on unseen netns init/exit code.

Study notes:
- Minimal file; it tells you SMC namespaces primarily carry pnet mapping state.
