# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_flop_reset.h

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_flop_reset.h`
- Purpose: public declarations for the flop-reset workaround.
- Important symbols/configuration: `etnaviv_flop_reset_ppu_require()`, `..._init()`, `..._run()`.
- Dependencies: forward declarations of chip identity, driver private state, and GPU.
- Integration role: lets core driver init allocate persistent workaround data and lets buffer submission inject the workaround conditionally.
- Risks: tiny API surface, but it introduces a new long-lived driver-private buffer dependency.
- Study notes: presence of `init` and `run` split mirrors the persistent-buffer design in the `.c` file.
