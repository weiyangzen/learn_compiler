# Research: sources/binutils-gdb/gprof/hist.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/hist.c`
Purpose: manages execution histograms: reading/writing histogram records, mapping bins to symbols, and printing the flat profile.

Important symbols: globals `histograms`, `num_histograms`, `hist_scale`, unit strings, `hist_read_rec`, `hist_write_hist`, `hist_assign_samples`, `hist_print`, `hist_check_address`, `hist_clip_symbol_address`. `scale_and_align_entries` adjusts function entry bins using `offset_to_code`; `hist_assign_samples_1` apportions each bin across overlapping symbols.

Dependencies/integration: tied to `gmon_io`, `symtab`, `corefile`, `sym_ids`, output helpers, and generated `flat_blurb`. Uses `core_bfd` endianness and executable text layout.

Risks/study notes: overlapping histogram ranges are fatal unless exactly identical; merged histograms must agree on units/scale. Sample attribution depends on sorted symbol ranges and can be sensitive around entry-point alignment and sparse/gapped symbol tables.
