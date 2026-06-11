# Research: sources/bpf-next/lib/test_hexdump.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_hexdump.c`
- Purpose: randomized selftest for `hex_dump_to_buffer()` formatting and truncation behavior across rowsizes, groupsizes, ASCII mode, and output buffer lengths.
- Important symbols: reference data arrays `data_b`, `data_a`, expected string tables `test_data_*`, `test_hexdump_prepare_test()`, `test_hexdump()`, `test_hexdump_overflow()`, counters `total_tests` and `failed_tests`.
- Dependencies/config: `hex_dump_to_buffer`, random helpers, endian config via `CONFIG_CPU_BIG_ENDIAN`.
- Integration role: deterministic/reference-based unit test module for `lib/hexdump.c`.
- Risks/study notes: randomized input lengths mean coverage varies per load, but expected output is computed consistently. Overflow testing validates both returned length and sentinel-preserved tail bytes.
