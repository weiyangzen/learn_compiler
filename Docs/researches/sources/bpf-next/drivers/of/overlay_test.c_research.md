# Research: sources/bpf-next/drivers/of/overlay_test.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/overlay_test.c`
- Purpose: KUnit tests for test-managed overlay application and cleanup behavior.
- Important symbols/config: tests `of_overlay_apply_kunit_apply`, `..._platform_device`, `..._cleanup`; relies on `kunit_overlay_test`, `of_overlay_apply_kunit()`, and managed `of_node_put_kunit()`.
- Dependencies/integration: validates that applying an overlay adds a live DT node and a platform device, and that KUnit cleanup removes both.
- Risks/study notes: skips when OF root or overlay support is missing; cleanup test builds a fake KUnit context specifically to verify automatic teardown semantics.
