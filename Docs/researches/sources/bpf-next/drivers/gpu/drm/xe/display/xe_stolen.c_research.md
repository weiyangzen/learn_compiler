# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_stolen.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_stolen.c`
Implements display-side stolen-memory node allocation and query helpers on top of xe BO/stolen management. Important behavior includes constrained pinned stolen BO allocation within ranges, node removal, initialized/allocated checks, and translating a node to stolen offset/GPU address/size via resource cursors and `xe_ttm_stolen_gpu_offset()`; it depends on xe BO/stolen manager/validation helpers. Integration role is the parent-interface backend for shared display code that manages stolen allocations; risk is low, but callers must respect the 4K minimum start adjustment and pinned BO semantics.
