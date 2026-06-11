# Research: sources/binutils-gdb/gdb/reggroups.c

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/reggroups.c`
- Purpose: implements register-group registration and default group membership logic.
- Core model:
  - `reggroups` container is stored per `gdbarch` via `registry<gdbarch>`.
  - Constructor preloads default groups: `general`, `float`, `system`, `vector`, `all`, `save`, `restore`.
- Important symbols:
  - `reggroup_new` and `reggroup_gdbarch_new` allocate group objects on heap or gdbarch obstack.
  - `reggroup_add` appends a group to an architecture with duplicate-name assertion.
  - `gdbarch_reggroups` returns the registered vector.
  - `default_register_reggroup_p` classifies a register based on name presence, vector/float type, and whether it is raw.
  - `reggroup_find` performs name lookup.
- CLI integration:
  - `maintenance print reggroups` emits a table of group names and whether they are `user` or `internal`.
- Dependencies:
  - Uses `register_type` from regcache, gdbarch register metadata, `registry`, CLI/UI output, and obstack allocation helpers.
- Integration role: group metadata drives register save/restore selection and user-facing register listings.
- Risks:
  - `system_reggroup` is predeclared but not selected by `default_register_reggroup_p`; membership must come from architecture-specific overrides if needed.
  - Group uniqueness is enforced only by name assertion.
- Study notes: this file explains why `save_reggroup` / `restore_reggroup` in regcache are raw-register-oriented by default.
