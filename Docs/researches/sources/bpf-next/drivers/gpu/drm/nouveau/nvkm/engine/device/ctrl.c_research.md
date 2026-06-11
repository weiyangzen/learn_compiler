# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/ctrl.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/ctrl.c`
- Purpose: implementation of the NVKM control object for userspace power-state queries and user power-state selection.
- Important symbols: `nvkm_control_mthd_pstate_info()` reports state counts and current AC/DC policy; `nvkm_control_mthd_pstate_attr()` enumerates clock domains, returns min/max MHz for a selected pstate/current state, and advances `index` to the next domain; `nvkm_control_mthd_pstate_user()` applies requested user state via `nvkm_clk_ustate()`; `nvkm_control_mthd()` dispatches `NVIF_CONTROL_PSTATE_*`; `nvkm_control_oclass` binds the object to `NVIF_CLASS_CONTROL`.
- Dependencies/integration: depends on `nvif` ioctl/unpack helpers and on `struct nvkm_clk` state/domain structures. This is a userspace-facing object layered over the core object system.
- Risks/study notes: ABI validation is strict on versions and enum ranges, but absent clocks degrade to `-ENODEV` or sentinel values. The domain iteration logic uses `mname` presence to filter visible domains, so userspace ordering is defined by the clock domain table layout.
