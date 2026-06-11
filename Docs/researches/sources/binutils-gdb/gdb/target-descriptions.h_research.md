# Research: sources/binutils-gdb/gdb/target-descriptions.h

Source group: `group-000365-300f52de40f4`
Grouped report: `Docs/researches/groups/group-000365-300f52de40f4_research.md`

## `sources/binutils-gdb/gdb/target-descriptions.h`

Purpose: public interface for GDB-side target-description fetching, register integration, pseudo-register hooks, and description/query helpers.

Important symbols/configuration:
- Lifecycle APIs: `target_find_description`, `target_clear_description`, `target_current_description`.
- Pseudo-register hook setters: `set_tdesc_pseudo_register_name/type/reggroup_p`.
- Unknown-register callback type: `tdesc_unknown_register_ftype`.
- Register integration API: `tdesc_use_registers`, `tdesc_data_alloc`, numbered/unnumbered register helpers, `tdesc_found_register`, `tdesc_register_bitsize`.
- Accessors: `tdesc_architecture`, `tdesc_osabi`, `tdesc_compatible_p`, `tdesc_property`, `tdesc_has_registers`, `tdesc_find_feature`, `tdesc_feature_name`, `tdesc_register_name/type`, `tdesc_find_type`, `tdesc_register_in_reggroup_p`.
- Construction helpers: `set_tdesc_architecture`, `set_tdesc_property`, `tdesc_add_compatible`.

Dependencies:
- `gdbsupport/tdesc.h` for target-description model types.
- `gdbarch.h` for architecture callback typedefs and register numbering integration.

Integration role:
- Contract used by architecture init code to validate XML-described registers, pin fixed regnums, and hand control of register metadata to the generic target-description layer.

Risks:
- The unknown-register callback explicitly allows returning lower-than-proposed regnums; callers must avoid collisions manually.
- Header comments make call-order assumptions: `tdesc_use_registers` is intended only after validation in arch init.

Study notes:
- This header exposes only GDB-facing pieces; lower-level target-description data structures live in `gdbsupport/tdesc.h`.
- Selftest-only `record_xml_tdesc` is gated by `GDB_SELF_TEST`.
