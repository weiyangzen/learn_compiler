# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_fops.h

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_fops.h`
- Purpose: tiny header exporting file-operation related entry points.
- Important symbols/configuration: `atomisp_qbuffers_to_css()`, `atomisp_vb2_ops`, and `atomisp_fops`.
- Dependencies: `atomisp_subdev.h`.
- Integration role: shared declarations used by subdev/video setup and ioctl/streaming code.
- Risks: none beyond reflecting the layering choice that VB2 enqueue helpers are called from multiple places.
- Study notes: mainly a navigation aid.
