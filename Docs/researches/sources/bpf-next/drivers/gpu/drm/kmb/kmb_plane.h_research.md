# Research: sources/bpf-next/drivers/gpu/drm/kmb/kmb_plane.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/kmb/kmb_plane.h`
Purpose: plane-related constants and small shared structs. Important symbols: layer interrupt aggregation macros, `KMB_MAX_PLANES`, `enum layer_id`, `enum sub_plane_id`, `struct kmb_plane`, `struct layer_status`, and `struct disp_cfg`. Integration role: shared by plane code and main driver IRQ handling. Risks/study notes: duplicate `POSSIBLE_CRTCS` define and mismatch between `KMB_MAX_PLANES == 2` and `enum layer_id` covering four layers are notable; those choices directly constrain how much hardware the driver exposes.
