# Research: sources/bpf-next/drivers/dma/ti/k3-psil-j721s2.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-j721s2.c`
Static PSI-L map for J721S2, covering main-domain CPSW2G, CSI2RX, SA2UL, MCU peripherals, and packet/transfer PDMA groups. Important distinctions are separate `MAIN_CPSW2G`, `MAIN SA2UL`, and MCU-domain mappings, plus relatively small destination map compared with source coverage. Integration role: chosen for family `J721S2` by `k3-psil.c`. Study note: destination entries are intentionally sparse because `psil_get_ep_config()` can fall back to the symmetric source entry when no explicit TX entry exists.
