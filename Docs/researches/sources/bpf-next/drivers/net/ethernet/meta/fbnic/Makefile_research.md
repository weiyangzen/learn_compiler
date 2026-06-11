# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/Makefile

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/Makefile`
- Purpose: defines the `fbnic` composite object and its constituent compilation units.
- Important symbols/configuration: `fbnic-y := ...` lists CSR/debugfs/devlink/ethtool/firmware/logging/stats/hwmon/IRQ/MAC/netdev/PCI/phylink/RPC/MDIO/PTP/TLV/TXRX modules.
- Dependencies: controlled by `CONFIG_FBNIC`; module name is `fbnic.o`.
- Integration role: reveals subsystem decomposition of the Meta driver without needing the rest of the sources.
- Risks: ordering is mostly informational, but missing object entries here would silently exclude functionality from the build.
- Study notes: this list is a good roadmap for codebase exploration; `fbnic_csr.c` and `fbnic.h` align with this modular split.
