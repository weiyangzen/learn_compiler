# Research: sources/bpf-next/net/sysctl_net.c

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/sysctl_net.c`
- Purpose: provides the generic `/proc/sys/net` namespace-aware sysctl root and safe registration helpers for per-network-namespace sysctls.
- Important symbols: `net_sysctl_root`, `sysctl_pernet_ops`, `register_net_sysctl_sz`, and `ensure_safe_net_sysctl`.
- Configuration/dependencies: compiled under networking core; uses `current->nsproxy->net_ns`, capability checks against `CAP_NET_ADMIN`, and per-net `struct ctl_table_set`.
- Integration role: establishes the sysctl set for each netns, translates permissions/ownership into the namespace’s user namespace, and offers exported helpers used by networking subsystems to register per-net sysctls safely.
- Risks: `ensure_safe_net_sysctl` only hardens non-init netns registrations and mutates writable entries in place if they point at kernel/module global data; callers that accidentally share globals across namespaces may silently lose write permissions after a warning. Study this file before adding any per-net sysctl table.
