# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/Makefile

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/Makefile`
- Purpose: Kbuild recipe for the `ib_ipoib` module.
- Important symbols/configuration: always-built objects under `CONFIG_INFINIBAND_IPOIB` are `ipoib_main.o`, `ipoib_ib.o`, `ipoib_multicast.o`, `ipoib_verbs.o`, `ipoib_vlan.o`, `ipoib_ethtool.o`, `ipoib_netlink.o`; optional objects are `ipoib_cm.o` and `ipoib_fs.o`.
- Dependencies/integration: maps directly to Kconfig options from the previous file and controls final module composition.
- Risks: no runtime logic here; the main significance is feature gating by config.
- Study notes: useful for scoping future source review of IPoIB by showing which translation units exist in baseline, connected-mode, and debug builds.
