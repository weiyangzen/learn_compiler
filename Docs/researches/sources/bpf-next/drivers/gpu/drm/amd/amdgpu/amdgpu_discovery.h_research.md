# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_discovery.h

Source group: `group-001323-0134e17218b1`
Grouped report: `Docs/researches/groups/group-001323-0134e17218b1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_discovery.h`
- Purpose: public interface and storage definition for discovery support.
- Important symbols/config: `DISCOVERY_TMR_SIZE`, `DISCOVERY_TMR_OFFSET`; `struct amdgpu_discovery_info` with `debugfs_blob`, sysfs root `ip_top`, TMR `offset`/`size`, `bin`, and `reserve_tmr`.
- Dependencies: requires `linux/debugfs.h`; forward-declares `struct amdgpu_device`, `struct drm_printer`, `struct amdgpu_gmc_memrange` usage through function prototypes.
- Integration role: this is the state carried inside `adev->discovery`, plus the exported entry points used by core init/teardown and NPS/devcoredump consumers.
- Risks: minimal by itself; the main ABI surface is that callers rely on `bin`, `offset`, `size`, and `reserve_tmr` semantics established in the `.c` file.
- Study notes: the header is intentionally small; most behavior is in `amdgpu_discovery.c`.
