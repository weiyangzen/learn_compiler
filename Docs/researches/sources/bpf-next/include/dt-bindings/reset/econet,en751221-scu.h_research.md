# Research: sources/bpf-next/include/dt-bindings/reset/econet,en751221-scu.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/econet,en751221-scu.h`
Purpose: Econet EN751221 SCU reset-line IDs. Important symbols: XPON/FE/QDMA/crypto/SAR/UART/GDMA/I2C/PCIe/USB/XSI/GFAST/DMT and other telecom/network blocks. Dependencies: none. Integration: DTS reset consumers use these IDs against the EN751221 reset controller. Risks/study: dense flat enum; several names indicate line-card or DSL-specific datapaths.
