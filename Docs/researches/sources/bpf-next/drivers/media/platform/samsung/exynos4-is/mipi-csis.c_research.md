# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/mipi-csis.c

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/mipi-csis.c`
- Purpose: Samsung MIPI-CSI2 receiver subdevice driver covering DT parsing, PM, PHY/regulator/clock management, format negotiation, stream control, IRQ handling, and non-image packet capture.
- Important symbols: `struct csis_state`, `s5pcsis_formats[]`, `s5pcsis_start_stream()/stop_stream()`, pad ops, `s5pcsis_irq_handler()`, DT parser, PM suspend/resume, OF match table with per-SoC interrupt masks.
- Dependencies/config: uses generic PHY, regulators, clocks, runtime PM, media subdev APIs, and OF endpoint parsing; integrates upward through `media-dev.c`.
- Integration role: converts external MIPI sensor traffic into an internal media-graph source entity, preserving media-bus format and resolution across sink/source pads.
- Risks: stream enable resumes PM before taking the state mutex, so stream/power races rely on `state->flags`; non-image packet buffer is a one-shot pointer cleared in IRQ context, so consumers must rearm it each use.
- Study notes: active format is shared between sink and source pads; data alignment switches between 32-bit and 24-bit based on selected pixel code; suspend resumes streaming automatically if `ST_STREAMING` was still set.
