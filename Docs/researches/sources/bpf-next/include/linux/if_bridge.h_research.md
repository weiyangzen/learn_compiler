# Research: sources/bpf-next/include/linux/if_bridge.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_bridge.h`
- Purpose: internal bridge-side interface for bridge IP address descriptors, per-port flag bits, ioctl hook registration, multicast snooping helpers, VLAN/MST helpers, and FDB/port queries.
- Important symbols: `struct br_ip`, `struct br_ip_list`, bridge port flags (`BR_HAIRPIN_MODE` through `BR_NEIGH_VLAN_SUPPRESS`), `brioctl_set()`, `br_ioctl_call()`, multicast/VLAN/FDB query helpers.
- Dependencies/integration: tied to `net_device`, `bridge_vlan_info`, list/bitops, and build-time bridge config. Provides stubbed fallbacks when `CONFIG_BRIDGE*` is disabled.
- Risks: behavior changes sharply with config guards; callers must tolerate `false`/`-EINVAL`/`NULL` stubs. The flag space is effectively shared with bridge core logic, so semantic drift matters.
- Study notes: useful for understanding how non-bridge subsystems query bridge state without directly depending on bridge internals.
