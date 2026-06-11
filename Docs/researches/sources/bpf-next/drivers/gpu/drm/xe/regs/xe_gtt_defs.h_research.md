# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gtt_defs.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gtt_defs.h`
Defines GGTT/PPGTT PTE/PDE bit meanings and masks, including PAT bits, address masks, VFID bits, GuC GGTT top, page-size bits, display-mapped bits, and presence/RW flags. This file is the low-level page-table vocabulary used by framebuffer/DPT/GGTT code. Integration role is memory-mapping correctness; risk is that many bits are generation-specific (`XELPG`, `XE2`) and easy to misuse if mixed across address-translation modes.
