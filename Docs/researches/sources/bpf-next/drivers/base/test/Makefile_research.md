# Research: sources/bpf-next/drivers/base/test/Makefile

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/test/Makefile`
- Purpose: build rules for the base-driver tests.
- Important symbols/config: objects for `test_async_driver_probe.o`, `root-device-test.o`, `platform-device-test.o`, `property-entry-test.o`; special `CFLAGS_property-entry-test.o += $(DISABLE_STRUCTLEAK_PLUGIN)`.
- Dependencies: Kconfig symbols from the adjacent `Kconfig`.
- Integration role: maps test configs to kernel objects/modules.
- Risks/study notes: the structleak plugin is explicitly disabled for `property-entry-test`, indicating the test depends on exact property layout/initialization behavior.
