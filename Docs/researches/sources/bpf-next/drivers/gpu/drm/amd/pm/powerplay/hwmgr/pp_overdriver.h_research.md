# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_overdriver.h

Source group: `group-001584-43cbccac5f94`
Grouped report: `Docs/researches/groups/group-001584-43cbccac5f94_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_overdriver.h`
- Purpose: declares the fuse-default ABI used by the overdriver helper.
- Important symbols: `struct phm_fuses_default` is a fixed 10-field record keyed by `uint64_t key`; `pp_override_get_default_fuse_value()` is the sole exported function.
- Dependencies/integration: pulls in `<linux/types.h>` and `<linux/kernel.h>`; other hwmgr code can include this header without needing the backing table details.
- Risks/study notes: no helper comments explain units/meaning of `VFT*` coefficients; callers must provide storage for `result` and interpret the coefficients consistently.
