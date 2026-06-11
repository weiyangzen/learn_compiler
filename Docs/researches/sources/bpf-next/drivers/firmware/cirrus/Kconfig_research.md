# Research: sources/bpf-next/drivers/firmware/cirrus/Kconfig

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/cirrus/Kconfig`
- Purpose: configuration surface for the Cirrus `cs_dsp` core and its KUnit support.
- Important configuration: hidden core symbol `FW_CS_DSP`, helper module `FW_CS_DSP_KUNIT_TEST_UTILS`, and `FW_CS_DSP_KUNIT_TEST` which depends on `KUNIT`, `REGMAP`, and `FW_CS_DSP`, defaults with `KUNIT_ALL_TESTS`, and selects the utils module.
- Dependencies/integration: this file controls whether the reusable DSP loader and its dedicated tests are built.
- Risks/study notes: `FW_CS_DSP` itself is non-user-facing here, implying it is selected elsewhere; test utilities can be built independently of the full KUnit test bundle.
