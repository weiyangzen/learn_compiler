# Research: sources/bpf-next/arch/openrisc/kernel/setup.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/setup.c`
- Purpose: main architecture setup: memory reservation, CPU info, FDT selection, delay calibration, `/proc/cpuinfo`.
- Important symbols: `setup_memory`, `cpuinfo_or1k`, `setup_cpuinfo`, `or1k_early_setup`, `calibrate_delay`, `setup_arch`, `cpuinfo_op`.
- Dependencies/integration: depends on memblock, DT CPU nodes, SPR feature registers, jump labels, paging init.
- Risks/study notes: `extract_value_bits()` is suspicious: `(0 << width)` always yields zero, so helper is broken if used later; fallback clock-frequency warning omits actual default assignment. Output labels for `immu`/`dmmu` in `/proc/cpuinfo` appear swapped.
