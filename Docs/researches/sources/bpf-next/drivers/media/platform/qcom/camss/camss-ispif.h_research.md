# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-ispif.h

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-ispif.h`
- Purpose: ISPIF public definitions for line/device state and exported init/register helpers.
- Important symbols: `enum ispif_intf` enumerates `PIX0`, `RDI0`, `PIX1`, `RDI1`, `RDI2`; `struct ispif_line` stores per-line routing and pad state; `struct ispif_device` stores shared MMIO, clocks, reset completions, locks, command shadow state, and owned lines.
- Dependencies/integration: paired with `camss-ispif.c`; each `ispif_line` is a V4L2 subdevice in the media graph, while `ispif_device` is the shared hardware block.
- Risks/study notes: `MSM_ISPIF_VFE_NUM` is fixed at 2, matching the reset completion array and interface command shadows, so scaling beyond two VFEs would require structural changes.
