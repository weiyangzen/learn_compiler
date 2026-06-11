# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/Makefile

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/Makefile`
- Purpose and symbols: links the switch driver from many component objects, conditionally adding `lan966x_dcb.o` and `lan966x_vcap_debugfs.o`, and injects include paths for shared `vcap` and `fdma` headers.
- Integration, risks, study notes: the object list is a good high-level architecture map: main datapath, switchdev/FDB/MDB/VLAN, QoS schedulers, PTP, FDMA, XDP, VCAP, mirroring, policing, and LAG are separate translation units.
