# Research: sources/bpf-next/include/dt-bindings/reset/eswin,eic7700-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/eswin,eic7700-reset.h`
Purpose: ESWIN EIC7700 reset-line IDs. Important symbols: an extensive SoC-wide namespace covering NOCs, GPU/DSP/D2D/DDR/TCU/NPU/HSP/PCIe/I2C/UART/SSI/WDT/U84/SCPU/LPCPU/video/display/security/timers and many fabric resets. Dependencies: none. Integration: DTS reset-controller consumers use these indices for fine-grained control. Risks/study: very large ABI surface with many interconnect resets; names often encode reset domain (`AXI`, `CFG`, `PRST`, `ARST`, `CORE`) and that detail matters.
