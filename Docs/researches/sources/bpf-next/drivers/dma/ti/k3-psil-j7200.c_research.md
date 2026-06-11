# Research: sources/bpf-next/drivers/dma/ti/k3-psil-j7200.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-j7200.c`
Static PSI-L map for J7200, with packet-mode PDMA endpoints, McASP-special PDMA endpoints, CPSW5/CPSW0 Ethernet, MCU peripherals, and SA2UL. Important symbols are the `j7200_src_ep_map`, `j7200_dst_ep_map`, and `j7200_ep_map` export. Integration role: selected at runtime for family `J7200` and used to answer `psil_get_ep_config()` lookups. Study note: this file shows a common K3 pattern of pairing main-domain and MCU-domain peripherals inside one SoC map.
