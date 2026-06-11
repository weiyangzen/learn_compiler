# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-pre.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-pre.c`
- PRE driver for tiled/linear framebuffer prefetch and reformat into IRAM staging memory. It exposes lookup/get/put/configure/update routines and maintains a safe update window while streaming.
- Key symbols are `ipu_pre_lookup_by_phandle()`, `ipu_pre_get_available_count()`, `ipu_pre_get()/put()`, `ipu_pre_configure()`, `ipu_pre_update()`, and modifier handling in `ipu_pre_configure_modifier()`. It supports `DRM_FORMAT_MOD_LINEAR`, `DRM_FORMAT_MOD_VIVANTE_TILED`, and `DRM_FORMAT_MOD_VIVANTE_SUPER_TILED`.
- Integration role is as a helper engine consumed by PRG. Risks/study notes: update waits on a polled “safe window” heuristic with a fixed timeout; probe permanently enables the AXI clock until remove; the visible logic assumes single-buffer tiled modes and one-plane formats downstream.
