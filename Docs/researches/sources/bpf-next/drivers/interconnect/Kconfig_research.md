# Research: sources/bpf-next/drivers/interconnect/Kconfig

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/interconnect/Kconfig`
- Purpose: top-level Kconfig menu for the on-chip interconnect subsystem.
- Important symbols/config: `INTERCONNECT` gates the whole framework; vendor submenus are sourced from `imx`, `mediatek`, `qcom`, and `samsung`; optional configs are `INTERCONNECT_CLK` and `INTERCONNECT_KUNIT_TEST`.
- Dependencies: `INTERCONNECT_CLK` depends on `COMMON_CLK`; `INTERCONNECT_KUNIT_TEST` depends on `KUNIT` and defaults to `KUNIT_ALL_TESTS`.
- Integration role: this file controls whether the generic interconnect core, provider drivers, clock wrapper, and KUnit tests are visible to the build.
- Risks/study notes: only build-time wiring is visible here; no provider selection beyond the sourced vendor subtrees is shown in this prompt.
