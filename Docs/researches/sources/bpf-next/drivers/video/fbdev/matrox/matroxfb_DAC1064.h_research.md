# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_DAC1064.h

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_DAC1064.h`
Purpose: register map and shared constants for MGA1064/Gx00 DAC programming, plus exported switch/global-init declarations. Important symbols: `M1064_*`/`DAC1064_*` register indices and bitfields, `enum POS1064`, and optional externs `matrox_mystique`, `matrox_G100`. Dependencies/integration: included across Matrox DAC, PLL, I2C, and CRTC2 code to keep register offsets synchronized. Risks/study notes: it is effectively hardware ABI; mistakes in these constants would corrupt clock/output programming across multiple compilation units.
