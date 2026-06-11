# Research: sources/bpf-next/include/dt-bindings/power/xlnx-zynqmp-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/xlnx-zynqmp-power.h`
Purpose: ZynqMP firmware power-domain IDs. Important symbols: RPU, R5 TCMs, USB/TTC/SATA/Ethernet/UART/SPI/I2C/SD/DP/GDMA/ADMA/NAND/QSPI/GPIO/CAN/GPU/PCIe. Dependencies: none. Integration: DTS power domains map onto the Xilinx firmware/PM API identifiers. Risks/study: numbering is sparse and firmware-defined, so treat it as externally owned ABI.
