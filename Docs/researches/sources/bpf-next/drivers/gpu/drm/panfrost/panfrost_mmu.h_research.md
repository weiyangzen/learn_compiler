# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_mmu.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_mmu.h`
- Purpose: Public MMU API for GEM/job/device code.
- Important symbols/config: declares map/unmap, init/fini/reset/suspend, AS refcounting, and MMU context get/put/create.
- Dependencies/integration/risks/study: this is the narrow boundary around a complex implementation; callers rely on it for both steady-state submission and teardown/reset recovery.
