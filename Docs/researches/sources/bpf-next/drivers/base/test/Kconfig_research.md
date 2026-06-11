# Research: sources/bpf-next/drivers/base/test/Kconfig

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/test/Kconfig`
- Purpose: Kconfig entries for device-core/base KUnit and module tests.
- Important symbols/config: `TEST_ASYNC_DRIVER_PROBE`, `DM_KUNIT_TEST`, `DRIVER_PE_KUNIT_TEST`.
- Dependencies: `m` for the async probe module, `KUNIT` for test suites.
- Integration role: gates which base-driver tests build into the kernel or modules.
- Risks/study notes: `DM_KUNIT_TEST` and `DRIVER_PE_KUNIT_TEST` default on under `KUNIT_ALL_TESTS`, so broad test configs automatically pull them in.
