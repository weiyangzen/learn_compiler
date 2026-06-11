# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_test.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_test.h`
- Purpose: test-only helper macros and base private-struct tagging for KUnit-aware runtime code.
- Important symbols/config: `enum xe_test_priv_id`, `struct xe_test_priv`, `XE_TEST_DECLARE`, `XE_TEST_ONLY`, `xe_cur_kunit_priv()`, gated by `CONFIG_DRM_XE_KUNIT_TEST`.
- Dependencies: KUnit only when enabled.
- Integration role: lets runtime code detect and safely interpret `current` test-private data without hard-linking production builds to KUnit logic.
- Risks: `xe_cur_kunit_priv()` assumes `test->priv` points to a struct with embedded `xe_test_priv`; misuse across unrelated `priv` payloads returns invalid casts unless ID is checked first.
- Study notes: this is the type-tagging mechanism used by live tests that stash richer params in `kunit->priv`.
