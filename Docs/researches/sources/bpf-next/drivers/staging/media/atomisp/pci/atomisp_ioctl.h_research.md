# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_ioctl.h

Source group: `group-003321-51352c6fb9de`
Grouped report: `Docs/researches/groups/group-003321-51352c6fb9de_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_ioctl.h`
- Purpose: declarations for ioctl-layer helpers and format tables.
- Important symbols/configuration: exports `atomisp_output_fmts`, format-bridge lookup helpers, `atomisp_pipe_check()`, stat-buffer allocation, and stream start/stop entry points.
- Dependencies: CSS header `ia_css.h`.
- Integration role: shared interface used by file-ops, subdev, and other control paths.
- Risks: minimal; just mirrors the central ioctl/stream-control surface.
- Study notes: useful for seeing which ioctl-layer helpers are reused outside `atomisp_ioctl.c`.
