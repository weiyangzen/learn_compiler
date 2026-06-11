# Research: sources/binutils-gdb/sim/ppc/spreg-gen.py

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/spreg-gen.py`
Python generator for `spreg.h`/`spreg.c` from a simple colon-delimited table, with optional switch-table generation for some accessors. Important functions are `load_table`, `gen_header`, `gen_source`, and the `Spreg` tuple; the study takeaway is that the authoritative data is the source table, not the generated C files.
