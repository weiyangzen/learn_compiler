# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_live_test_mod.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_live_test_mod.c`
- Purpose: live-test module entry aggregating live KUnit suites.
- Important symbols/config: external suite declarations and repeated `kunit_test_suite(...)` registrations.
- Dependencies: only suites compiled into `xe_live_test.o`.
- Integration role: this is the live KUnit module surface for BO, dma-buf, migrate, MOCS, and GuC G2G tests.
- Risks: missing extern/update causes live suite to be unregistered even if compiled elsewhere.
- Study notes: distinct from `xe_test_mod.c`, which is only a metadata module for non-live tests.
