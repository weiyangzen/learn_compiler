# Research: sources/bpf-next/drivers/fpga/tests/Kconfig

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/tests/Kconfig`
- Purpose: Kconfig entry for FPGA subsystem KUnit tests.
- Important symbols/config: `config FPGA_KUNIT_TESTS`, depends on `FPGA && FPGA_REGION && FPGA_BRIDGE && KUNIT=y`, defaults to `KUNIT_ALL_TESTS`.
- Dependencies: Test coverage is only enabled when the FPGA core, region, and bridge frameworks are built and KUnit is enabled.
- Integration role: Build-time switch controlling compilation of the test objects in `drivers/fpga/tests/Makefile`.
- Risks: The indentation on `help` uses a tab/space mix as shown; functionally it is still a standard Kconfig stanza, but formatting is worth preserving carefully in edits.
- Study notes: Tests are framework-level, not hardware-driver-specific; the dependency list hints the covered surface is bridge/region/manager infrastructure.
