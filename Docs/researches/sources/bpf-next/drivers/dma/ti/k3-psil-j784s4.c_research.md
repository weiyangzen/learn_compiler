# Research: sources/bpf-next/drivers/dma/ti/k3-psil-j784s4.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-j784s4.c`
Static PSI-L map for J784S4 with very broad peripheral coverage: multiple SPI groups, CPSW2G/CPSW9G/CPSW0, CSI2RX ranges, main and MCU SA2UL, MCU PDMA, and McASP/UART blocks. Important detail is the combination of many Ethernet fabrics with both main-domain and MCU-domain DMA clients, reflected in the multiple `PSIL_ETHERNET` regions. Integration role: selected for family `J784S4` and queried by K3 DMA code for thread metadata. Risk/study note: this is another data-heavy file where correctness hinges on exact IDs and endpoint flags; there is little self-checking beyond compile-time structure initialization.
