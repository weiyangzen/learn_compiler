# Research: sources/binutils-gdb/gdb/regcache-dump.c

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/regcache-dump.c`
- Purpose: maintenance/debugging utilities for printing register-cache structure and contents in several views.
- Important classes:
  - `register_dump_regcache`: dumps live regcache raw or cooked values.
  - `register_dump_reg_buffer`: dumps a placeholder register buffer when no live thread/registers exist.
  - `register_dump_none`: prints metadata only.
  - `register_dump_remote`: adds remote protocol register number / `g` packet offset / expedited status.
  - `register_dump_groups`: lists each register’s group memberships.
- Key flow:
  - `regcache_print` selects architecture, output stream, and dump strategy based on `enum regcache_dump_what`.
  - Maintenance commands are thin wrappers: `registers`, `raw-registers`, `cooked-registers`, `register-groups`, `remote-registers`.
- Dependencies:
  - Depends on `register_dump` base class from `regcache.h`, `regcache` accessors, remote-protocol helpers, register groups, UI output abstractions, and inferior/target state.
- Integration role: diagnostics only; no core runtime semantics, but useful for validating architecture register layouts and remote mappings.
- Risks:
  - Output is only as correct as `gdbarch` metadata and current regcache status.
  - For pseudo-register handling, raw dumps intentionally print `<cooked>` placeholders rather than synthesizing raw content.
- Study notes: useful companion to `regcache.c` and `reggroups.c` when understanding actual register tables at runtime.
