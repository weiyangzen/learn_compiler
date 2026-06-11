# Research: sources/binutils-gdb/gold/readsyms.cc

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/readsyms.cc`

Purpose: orchestrates input-file symbol discovery for gold, including ELF objects, archives, linker scripts, `--start-group/--end-group`, `--start-lib/--end-lib`, plugin-claimed files, and incremental-link bookkeeping.

Important symbols/configuration:
- `Unblock_token`: dummy `Task` used to release task-order blockers when symbol-reading fails before an `Add_symbols` task can be queued.
- `Read_symbols`: main task; key methods are `is_runnable`, `run`, `do_read_symbols`, `do_group`, `do_lib_group`, `do_whole_lib_group`, `requeue`, `incompatible_warning`.
- `Add_symbols`: serialized follow-up task that actually mutates linker state in command-line order.
- `Read_member`, `Check_script`, `Check_library`: incremental-link support tasks.
- `Input_group`, `Start_group`, `Finish_group`: support archive-group rescanning until undefined-symbol count stabilizes.
- `Read_script`: parses non-ELF/non-archive inputs as linker scripts.
- Option hooks: `warn_search_mismatch`, `whole_archive`, `has_plugins`, incremental mode via `layout_->incremental_inputs()`.

Dependencies:
- Core linker subsystems: `workqueue`, `symtab`, `object`, `archive`, `script`, `plugin`, `layout`, `incremental`, `dirsearch`.
- ELF/archive identification via `is_elf_object`, `Archive::armag/armagt/sarmag`, `make_elf_object`.
- Plugins via `plugins()->claim_file(...)`.

Integration role:
- This is the front half of link input ingestion: it converts command-line inputs into `Object`, `Archive`, or script-processing tasks, while preserving deterministic symbol-add order despite parallel file IO.
- It bridges early file classification with later symbol-table/layout mutation through `Add_symbols`, `Add_archive_symbols`, `Add_lib_group_symbols`, `Finish_group`, and script tasks.

Risks:
- Ordering depends on careful `Task_token` lifetimes; any missing blocker handoff can deadlock or reorder symbol addition.
- `do_read_symbols` mixes ownership transfer (`Input_file`, `Object`, `Archive`, plugin-claimed objects) and manual unlock/release paths; error-path leaks or double-unlocks are plausible maintenance hazards.
- Recursive retry on incompatible searched files increments `dirindex_` and re-enters `do_read_symbols`; subtle search-order bugs would live here.
- `Read_script` defers script parsing to avoid concurrent mutation of `General_options`; that constraint is easy to violate in future refactors.

Study notes:
- The core design split is “parallel read, serialized add.”
- Group handling uses undefined-symbol count deltas rather than explicit fixpoint sets.
- `--start-lib` is handled differently from archive groups: member symbol data is collected first, then processed by a dedicated lib-group task.
