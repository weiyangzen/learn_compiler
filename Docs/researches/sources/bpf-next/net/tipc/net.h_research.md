# Research: sources/bpf-next/net/tipc/net.h

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/net.h`
- Purpose: small interface for network-mode management and netlink entrypoints.
- Important symbols: exported `tipc_nl_net_policy[]` and prototypes for init/finalize/stop and net dump/set handlers.
- Dependencies/integration: used by node/netlink code to share the policy and unlocked `__tipc_nl_net_set()` variant.
- Risks: `__tipc_nl_net_set()` is an internal helper that assumes caller-managed locking, unlike `tipc_nl_net_set()`.
- Study notes: minimal file, but part of the netlink ABI surface because the policy array is shared.
