# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vnni_vl.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vnni_vl.s`
Purpose: VL variant of the VNNI tests for xmm/ymm widths. It verifies mask handling, broadcasts (`1to4`, `1to8`), disp8 thresholds, and syntax conversion for all four VNNI mnemonics under width-sensitive EVEX rules. Study note: the many different mask registers are useful because they ensure `%k` parsing is not accidentally hard-coded.
