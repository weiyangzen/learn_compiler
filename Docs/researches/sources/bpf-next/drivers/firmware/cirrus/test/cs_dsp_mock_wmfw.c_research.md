# Research: sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_mock_wmfw.c

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_mock_wmfw.c`
- Purpose: builds synthetic WMFW firmware images, including data blocks and algorithm/control metadata, for parser and loader tests.
- Important symbols: `struct cs_dsp_mock_wmfw_builder`, `cs_dsp_mock_wmfw_init()`, `cs_dsp_mock_wmfw_get_firmware()`, raw/info/data block helpers, and the algorithm-info block state machine `start_alg_info_block()` / `add_coeff_desc()` / `end_alg_info_block()`.
- Dependencies/integration: depends on KUnit, `wmfw.h` layout structs, and mock region-size helpers; drives `cs_dsp_load()` test coverage across ADSP2/HALO and multiple format versions.
- Risks/study notes: heavy format-version branching mirrors real parser complexity and can hide mismatches if the builders are wrong in the same way as the parser; builders assert on misuse instead of returning errors; default format version selection is DSP-type-dependent (`2` for ADSP2, `3` otherwise).
