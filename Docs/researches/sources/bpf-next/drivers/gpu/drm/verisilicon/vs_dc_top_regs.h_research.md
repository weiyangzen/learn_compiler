# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc_top_regs.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc_top_regs.h`
- Purpose: top-level DC register definitions for reset, IRQ, and chip-identification registers.
- Important symbols: `VSDC_TOP_IRQ_ACK`, `VSDC_TOP_IRQ_EN`, `VSDC_TOP_IRQ_VSYNC(n)`, and chip ID registers `MODEL/REV/CUSTOMER_ID`.
- Integration role: used by probe, IRQ handling, and hardware identity detection.
- Risks/study notes: minimal header but ABI-relevant because identity matching depends entirely on these offsets.
