# Research: sources/bpf-next/drivers/gpu/Kconfig

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/Kconfig`
Top-level GPU subtree config for the generic buddy allocator: `GPU_BUDDY` enables the allocator and `GPU_BUDDY_KUNIT_TEST` exposes KUnit coverage gated by `GPU_BUDDY && KUNIT`. Its only visible dependency chain is into test infrastructure; the integration role is to provide a reusable allocator primitive for DRM and possibly other GPU code. Risk is low but configuration visibility matters because tests default on under `KUNIT_ALL_TESTS`. Study note: this is the generic allocator switch, distinct from DRM’s wrapper option `DRM_BUDDY`.
