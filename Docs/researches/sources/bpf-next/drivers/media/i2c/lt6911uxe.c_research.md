# Research: sources/bpf-next/drivers/media/i2c/lt6911uxe.c

Source group: `group-002139-16082408b3e9`
Grouped report: `Docs/researches/groups/group-002139-16082408b3e9_research.md`

## `sources/bpf-next/drivers/media/i2c/lt6911uxe.c`
Purpose: HDMI-to-MIPI bridge V4L2 subdevice for Lontium LT6911UXE, with DV timings support, runtime PM-assisted streaming, GPIO reset/HPD IRQ handling, and regmap page-window access. Important symbols/config: CCI register macros (`REG_CHIP_ID`, `REG_HALF_PIX_CLK`, `REG_MIPI_TX_CTRL`), `struct lt6911uxe_mode`, timing cap `lt6911uxe_timings_cap_4kp30`, status parser `lt6911uxe_status_update()`, and IRQ-driven format/timing refresh in `lt6911uxe_threaded_irq_fn()`. Dependencies: ACPI matching, `v4l2-cci.h`, DV timings helpers, runtime PM, GPIOs, IRQs, media pad API. Integration role: identifies the bridge, parses a single 4-lane CSI-2 endpoint, reports detected HDMI timing as V4L2 DV timings, and enables/disables MIPI TX on stream operations. Risks: current implementation assumes 4 lanes and YUV422 8-bit only, detected timing reconstruction is partial (`hsync`/`vsync` from totals only), and IRQ/state updates happen without an obvious explicit device-level mutex. Study notes: start with `status_update()` because it defines the live-mode model; then read `set_format()` and control init to see how that model reaches userspace.
