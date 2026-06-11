# Research: sources/bpf-next/drivers/dma/ti/k3-psil-j721e.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-j721e.c`
Static PSI-L map for J721E with especially large coverage: SA2UL, PRU ICSSG, multiple PDMA groups, CSI2RX, CPSW9/CPSW0, MCU PDMA, and ADCs. Important configuration detail is the extensive thread-ID inventory, especially CSI2RX `0x4940-0x497f`, and McASP/PDMA group segmentation encoded by comments and macro choice. Integration role: primary data source for J721E PSI-L endpoint resolution. Risk/study note: the map is dense enough that review errors are easy; validating thread ranges against hardware manuals is more important here than understanding control flow because there is no logic beyond data initialization.
