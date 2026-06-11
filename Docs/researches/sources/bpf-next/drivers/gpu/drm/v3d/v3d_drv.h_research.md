# Research: sources/bpf-next/drivers/gpu/drm/v3d/v3d_drv.h

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_drv.h`
- Purpose: central private header for V3D types, queue/job structures, helpers, macros, and subsystem prototypes.
- Key symbols: `struct v3d_dev`, `v3d_queue_state`, `v3d_stats`, `v3d_file_priv`, `v3d_bo`, job structs, MMIO macros, wait macros, subsystem declarations.
- Dependencies/integration: every visible V3D source consumes this header; it defines the driver’s internal ABI.
- Risks/study notes: many structures reference subsystems not present in prompt; the custom wait macro is core to reset/MMU/cache flows and worth understanding first.
