# Research: sources/binutils-gdb/gprofng/src/gmon_basic_blocks.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_basic_blocks.cc`
Implements basic-block count record ingestion from gmon input. `bb_read_rec` reads block counts via `gmon_io_*`, resolves addresses through `sym_lookup`, and accumulates into `Sym::bb_addr[]`/`bb_calls[]` only when line granularity is enabled; version 0 records additionally skip historical strings and line metadata with `fskip_string`. Dependencies are `core_bfd`, `gmon_file_version`, `symtab`, and `basic_blocks.h`; notable risks are silent loss when a symbol has more than `NBBS` tracked blocks and total discard of BB counts unless `-l/--line` mode is active.
