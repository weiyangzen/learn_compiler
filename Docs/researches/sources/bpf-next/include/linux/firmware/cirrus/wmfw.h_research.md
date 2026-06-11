# Research: sources/bpf-next/include/linux/firmware/cirrus/wmfw.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/cirrus/wmfw.h`
- Purpose: on-disk firmware format description for Wolfson/Cirrus DSP firmware and coefficient files.
- Important symbols: packed structs for headers/footers (`wmfw_header`, `wmfw_footer`), core- and algorithm-ID blocks, algorithm metadata (`wmfw_adsp_alg_data`), coefficient descriptors (`wmfw_adsp_coeff_data`, `wmfw_coeff_item`), and constants for core types, memory regions, control flags, and metadata block types.
- Dependencies/integration: shared contract between firmware-producing tools and kernel DSP loaders; used directly by `cs_dsp` parsing code.
- Risks/study notes: all structs are `__packed` and mix little-endian and big-endian fields depending on block type, so parsers must be format-aware at field granularity. Region constants like `WMFW_HALO_*_PACKED` vs `*_LONG` are critical for address interpretation.
