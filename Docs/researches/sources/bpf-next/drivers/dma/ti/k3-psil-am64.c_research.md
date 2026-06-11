# Research: sources/bpf-next/drivers/dma/ti/k3-psil-am64.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-am64.c`
Static PSI-L map for AM64X, covering SAUL, ICSSG Ethernet, multiple PDMA blocks, ADCs, and CPSW2. Important differences from other maps are use of both transfer-mode (`PSIL_PDMA_XY_TR`) and packet-mode (`PSIL_PDMA_XY_PKT`) PDMA endpoints, plus explicit `mapped_channel_id`/flow assignments for Ethernet and SAUL. Integration role: supplies the thread-to-endpoint configuration lookup used by K3 UDMA/PSI-L consumers on AM64X. Study note: AM64 mixes industrial Ethernet and classic peripheral DMA heavily, so this map is useful for understanding channel/flow ownership.
