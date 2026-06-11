# Research: sources/binutils-gdb/gprof/gmon_io.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/gmon_io.c`
Purpose: low-level and format-aware I/O for `gmon.out` files, including GNU tagged format and old BSD/4.4BSD formats.

Important symbols: `gmon_input`, `gmon_file_version`, `gmon_histograms_first`; helpers for endian/size-aware reads and writes (`gmon_io_read_vma`, `gmon_io_write_vma`, raw arc helpers); top-level `gmon_out_read` and `gmon_out_write`. Pointer size/signedness are derived from `core_bfd`, so profile decoding follows the profiled binary’s ABI.

Dependencies/integration: depends on initialized `core_bfd`; delegates record handling to `hist_read_rec`, `cg_read_rec`, `bb_read_rec`, `cg_tally`, and writers in histogram/callgraph/basic-block modules. Uses `gmon_out.h` for tagged format and `gmon.h` for legacy layout.

Risks/study notes: format auto-detection is heuristic after the initial header read. Old BSD handling assumes histogram compatibility across merged files and treats mismatches as fatal. Cross-endian/cross-ABI correctness rests on BFD’s architecture metadata.
