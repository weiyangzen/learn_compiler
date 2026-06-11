# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_uds.h

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_uds.h`
Purpose: declares compact ABI structs for UDS/crop metadata: `struct sh_css_uds_info` and `struct sh_css_crop_pos`. The bit-size macros document expected packed widths (`4 * 16`, `2 * 16`).

Integration role: shared type definitions used in pipeline-global and internal CSS code when scaling/cropping metadata must cross module boundaries. Study note: the explicit size macros suggest firmware/layout coupling; field order changes would be ABI-sensitive.
