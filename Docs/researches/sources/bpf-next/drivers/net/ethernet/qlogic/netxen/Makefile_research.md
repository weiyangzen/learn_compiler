# Research: sources/bpf-next/drivers/net/ethernet/qlogic/netxen/Makefile

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/Makefile`
- Purpose: builds the NetXen NIC driver as one composite object.
- Important symbols: `netxen_nic-y := netxen_nic_hw.o netxen_nic_main.o netxen_nic_init.o netxen_nic_ethtool.o netxen_nic_ctx.o`.
- Dependencies: enabled by `CONFIG_NETXEN_NIC` from parent Kconfig/Makefile.
- Integration role: shows the driver’s source partitioning: hardware access, main netdev logic, init/firmware setup, ethtool surface, and context-management code.
- Risks: none beyond normal multi-object linkage expectations.
- Study notes: only five translation units are linked, so `netxen_nic.h` is the main shared header glue.
