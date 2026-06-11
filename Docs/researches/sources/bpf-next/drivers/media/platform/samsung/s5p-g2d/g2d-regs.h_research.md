# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d-regs.h

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d-regs.h`
- Purpose: register map, color-mode encodings, command bits, and basic hardware limits for the G2D block.
- Important symbols: `SOFT_RESET_REG`, `BITBLT_*`, `SRC_*`, `DST_*`, `COLOR_MODE()`, `ROP4_COPY`, `ROP4_INVERT`, `MAX_WIDTH`, `MAX_HEIGHT`, `CMD_V3_ENABLE_STRETCH`.
- Dependencies/integration: used by both the hardware helper layer and higher-level format definitions in `g2d.c`.
- Risks/study notes: this file exposes the engine as a fairly raw BitBLT pipeline; unsupported features like masking/pattern/clipping have register definitions but no visible driver plumbing in this subset.
