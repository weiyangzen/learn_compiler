# Research: sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi_regs.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/vlv_dsi_regs.h`
Purpose: full MMIO register map for VLV/BXT MIPI DSI controller, adapter, FIFOs, timing, interrupts, and port control. Important symbols include `MIPI_DEVICE_READY`, `MIPI_DSI_FUNC_PRG`, FIFO status/control registers, timing registers, `MIPI_CTRL`, `VLV_MIPI_PORT_CTRL`, and `BXT_MIPI_PORT_CTRL`; dependencies are only the generic display register macros. Integration role is foundational: nearly every DSI sequencing function in this subset writes or reads these macros; study risk is the large semantic surface and platform reuse of port A/C selection helpers, so tracing callsites is essential for understanding mode vs command sequencing.
