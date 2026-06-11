# Research: sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma3/irqsrcs_sdma3_5_0.h

Source group: `group-001574-05b67b140136`
Grouped report: `Docs/researches/groups/group-001574-05b67b140136_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/ivsrcid/sdma3/irqsrcs_sdma3_5_0.h`
Purpose: interrupt source ID definitions for SDMA3 5.0.

Important symbols: `SDMA3_5_0__SRCID__*` again mirrors the SDMA1/2 event set and values.

Dependencies/integration: part of the same interrupt-decoding layer for multi-engine SDMA hardware. The separate header namespace prevents macro collisions while preserving common source numbering.

Risks/study notes: this is another copy-style table, so drift across copies is the main maintenance risk. Visible content shows no divergence from SDMA2 beyond macro prefixing.
