# Research: sources/binutils-gdb/gdbserver/tdesc.h

Source group: `group-000410-d2d6f4351385`
Grouped report: `Docs/researches/groups/group-000410-d2d6f4351385_research.md`

## `sources/binutils-gdb/gdbserver/tdesc.h`
Purpose: gdbserver-side extension of generic target-description types, adding register layout, expedited-register metadata, cached XML, and architecture/OSABI fields.

Important symbols/configuration:
- `struct target_desc final : tdesc_element` with:
  - `reg_defs`
  - `registers_size`
  - `features`
  - non-IPA-only fields: `expedite_regs`, `xmltarget`, `arch`, `osabi`
- Public APIs: `copy_target_description`, `init_target_desc`, `current_target_desc`, `tdesc_contains_feature`.

Dependencies/integration:
- Wraps generic `gdbsupport/tdesc.h` with gdbserver-specific register representation (`regdef.h`) and OSABI support.
- Consumed by regcache, stop-reply building, and qXfer feature XML serving.

Risks/study notes:
- `xmltarget` cache can either hold literal XML prefixed by `@` or a filename indirection, so callers must use `tdesc_get_features_xml` rather than reading raw state.
- `registers_size` and `expedite_regs` are central for on-wire register packet correctness.
