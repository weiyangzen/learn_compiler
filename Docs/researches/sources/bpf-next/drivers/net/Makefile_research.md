# Research: sources/bpf-next/drivers/net/Makefile

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/Makefile`
- **Purpose:** Build manifest for network core and network driver subdirectories/files.
- **Important symbols:** `obj-$(CONFIG_AMT) += amt.o`, `obj-$(CONFIG_NETDEV_LEGACY_INIT) += Space.o`, `obj-$(CONFIG_ARCNET) += arcnet/`; many virtual/tunnel drivers are listed as direct objects or subdirs.
- **Dependencies/integration:** Reflects the split between “Networking Core Drivers” and “Networking Drivers”. ARCNET is built as a subdirectory under `drivers/net/arcnet/`.
- **Risks:** Some directories are always included (`obj-y += phy/`, `pse-pd/`, `mdio/`, `pcs/`) regardless of individual symbols at this level; readers should not assume all net code is symbol-gated here.
- **Study notes:** `IPVTAP` shares the `ipvlan/` directory with `IPVLAN`, hinting some features are co-built from the same subtree.
