# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_utils.h

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_utils.h`
- Purpose: generic macro framework for compact 2-bit capability-attribute bitmaps with generated enum, storage, and accessor helpers.
- Important symbols: `enum amdgpu_cap_attr` encodes `INVALID/RO/WO/RW`; `DECLARE_ATTR_CAP_CLASS_HELPERS(NAME)` emits a `NAME_caps` bitmap container plus `init/set/get/is_ro/is_wo/is_rw`; `DECLARE_ATTR_CAP_CLASS(NAME, LIST_MACRO)` builds an enum from an X-macro list and attaches helpers.
- Dependency surface: requires kernel bitmap helpers and `-EINVAL`; consumers must define a `LIST_MACRO` and use `enum NAME_cap_id`.
- Integration role: shared metaprogramming utility for compact capability tables, e.g. virtualization capability classes in `amdgpu_virt.h`.
- Risks: macro expansion assumes `NAME_COUNT` exists and that bitmap helper prototypes are visible; errors are runtime `-EINVAL`, so invalid enum/attr values are not compile-time constrained.
- Study notes: this is infrastructure, not policy. Look for `DECLARE_ATTR_CAP_CLASS(...)` uses to see actual capability domains and how read/write policy is consumed.
