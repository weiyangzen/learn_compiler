# Research: sources/bpf-next/drivers/gpu/drm/gma500/oaktrail.h

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail.h`
- Purpose: Oaktrail/MID hardware schema header: panel timing/GCT binary layouts, HDMI device state, and Oaktrail-specific function declarations.
- Key symbols/config: packed structs `oaktrail_timing_info`, `gct_r0/r1/r10`, `oaktrail_gct_data` mirror firmware binary tables; `oaktrail_hdmi_dev` stores PCI/MMIO pointers and saved HDMI register state.
- Dependencies/integration/risks: parsed by `mid_bios.c`, consumed by LVDS/Oaktrail display code, and used as ABI-like memory layouts. Study note: packed bitfields are compiler/layout sensitive, so this header is important for binary compatibility review.
