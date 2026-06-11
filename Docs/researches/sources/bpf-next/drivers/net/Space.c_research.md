# Research: sources/bpf-next/drivers/net/Space.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/Space.c`
- **Purpose:** Legacy boot-time netdevice configuration and ISA-era Ethernet autoprobing support.
- **Important symbols:** `struct netdev_boot_setup`, static `dev_boot_setup[8]`, `netdev_boot_setup_check()`, `netdev_boot_base()`, boot params `netdev=` and `ether=`, and `ethif_probe2()`/`net_olddevs_init()`.
- **Dependencies:** Netdevice core, init network namespace, `__setup` boot parameter parsing, old ISA probe entry points like `ne_probe` and `cs89x0_probe` behind config guards.
- **Integration role:** Lets legacy drivers read preconfigured IRQ/base/memory settings and triggers old-style probing for `eth0`..`eth7` at boot if `CONFIG_NETDEV_LEGACY_INIT` is enabled.
- **Risks:** Fixed-size setup table (`NETDEV_BOOT_SETUP_MAX 8`) and old probing model are inherently limited. `sprintf(name, "%s%d", prefix, unit)` is safe only because `prefix` is short and `IFNAMSIZ` bounds are assumed by convention.
- **Study notes:** This file is compatibility infrastructure, not modern probe logic; modern buses/drivers should not depend on it.
