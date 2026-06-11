# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_Ti3026.h

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_Ti3026.h`
Purpose: minimal public header for the Millennium TI3026 backend. Important symbols: conditional extern `matrox_millennium`. Dependencies/integration: included by the base driver to wire board detection to the proper `matrox_switch`. Risks/study notes: simple, but it forms the compile-time boundary between generic probe logic and legacy DAC-specific implementation.
