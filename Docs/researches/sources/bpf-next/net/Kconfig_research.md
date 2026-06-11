# Research: sources/bpf-next/net/Kconfig

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/Kconfig`
Purpose: top-level networking subsystem Kconfig menu. It gates core networking support and recursively includes protocol/subsystem Kconfig trees.

Important symbols/configuration:
- `menuconfig NET` is the global root and selects foundational helpers like `NLATTR`, `GENERIC_NET_UTILS`, `BPF`.
- Subtree includes relevant here: `source "net/9p/Kconfig"`, `source "net/appletalk/Kconfig"`, `source "net/atm/Kconfig"`.
- `CONFIG_INET`, `CONFIG_NETFILTER`, `CONFIG_WIRELESS`, `CONFIG_NET_9P`, `CONFIG_ATALK`, `CONFIG_ATM` are major feature toggles exposed from here or included subtrees.
- Misc generic toggles affecting networking internals include `PCPU_DEV_REFCNT`, `MAX_SKB_FRAGS`, `RPS`, `XPS`, `PAGE_POOL`, `ETHTOOL_NETLINK`.

Dependencies/integration:
- This file is the entry point wiring all net/ subdirectories into kernel configuration.
- Included subsystem Kconfigs determine whether corresponding `net/*/Makefile` objects are built.

Risks:
- Large umbrella file; the main risk is misreading included subtree dependencies as local definitions.
- Several defaults are `y`; enabling `NET` pulls in substantial supporting infrastructure automatically.

Study notes:
- For subset A, the important observation is that AppleTalk and ATM are optional subtrees under `NET`, while 9P is also sourced from here but its detailed Kconfig is not shown.
