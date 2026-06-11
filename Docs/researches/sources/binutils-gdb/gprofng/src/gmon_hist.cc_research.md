# Research: sources/binutils-gdb/gprofng/src/gmon_hist.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_hist.cc`
Handles histogram record parsing and sample-to-symbol attribution. `read_histogram_header` validates consistency of profiling units/scale, `hist_read_rec` merges histogram bins across matching address ranges, `scale_and_align_entries` adjusts symbol entry bins for architectures with entry masks, and `hist_assign_samples_1` proportionally credits each bin’s samples across overlapping symbols using `sym->hist.scaled_addr` and `sym->hist.time`. Dependencies are `core_bfd`, `offset_to_code`, `symtab`, and global histogram state; the biggest visible risk is indexing `symtab->base[j + 1]` while iterating `j < symtab->len`, which assumes an extra sentinel symbol that is not shown here.
