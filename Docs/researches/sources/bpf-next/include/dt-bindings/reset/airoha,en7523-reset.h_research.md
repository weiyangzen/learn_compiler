# Research: sources/bpf-next/include/dt-bindings/reset/airoha,en7523-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/airoha,en7523-reset.h`
Purpose: Airoha EN7523 reset-line IDs. Important symbols: resets are grouped by comment into `RST_CTRL2` then `RST_CTRL1`, covering XPON/XSI/NPU/audio/HSI/WDMA/WOE/TDMA/PCIe/USB/etc. Dependencies: none. Integration: DTS reset consumers use these IDs on the EN7523 reset controller. Risks/study: numeric sequence crosses register-bank boundaries, so comments are important for correlating IDs to hardware registers.
