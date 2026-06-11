# Research: sources/binutils-gdb/gdb/target-descriptions.c

Source group: `group-000365-300f52de40f4`
Grouped report: `Docs/researches/groups/group-000365-300f52de40f4_research.md`

## `sources/binutils-gdb/gdb/target-descriptions.c`

Purpose: implements GDB’s runtime handling of XML target descriptions, including architecture/type materialization, register numbering, CLI plumbing, XML/C regeneration, and self-test comparison of generated descriptions.

Important symbols/configuration:
- `make_gdb_type` and nested `gdb_type_creator`: convert `tdesc_type*` trees into `struct type *`, covering builtins, IEEE/extended floats, vectors, structs, unions, flags, and enums.
- `target_desc`: concrete target-description object with `arch`, `osabi`, `compatible`, `properties`, `features`, and cached `xmltarget`.
- `tdesc_arch_data` / `tdesc_arch_reg` plus registry key `tdesc_data`: per-`gdbarch` register/type cache and pseudo-register callbacks.
- `target_find_description` / `target_clear_description`: fetch from user file, target XML object, or target hook, then try `gdbarch_update_p`.
- Register helpers: `tdesc_numbered_register`, `tdesc_use_registers`, `tdesc_register_name`, `tdesc_register_type`, `tdesc_register_in_reggroup_p`.
- Maintenance/CLI commands: `set/show/unset tdesc filename`, `maintenance print c-tdesc`, `maintenance print xml-tdesc`, `maintenance check xml-descriptions`.

Dependencies:
- Core architecture/type APIs: `gdbarch`, `builtin_type`, composite/flags type builders, `reggroup`.
- XML target-description layer: `gdbsupport/tdesc.h`, `xml-tdesc.h`, `file_read_description_xml`, `string_read_description_xml`, `print_xml_feature`.
- Inferior/target state: `current_inferior()`, target hooks, `target_desc_info`.
- BFD/osabi helpers: `bfd_scan_arch`, `gdbarch_osabi_name`, compatibility predicates.

Integration role:
- Bridges remote/local XML descriptions into live `gdbarch` state.
- Supplies register metadata callbacks after an architecture opts into target-described registers.
- Provides codegen paths to turn XML descriptions into checked-in C initializers or feature builders.
- Selftest path validates parity between dynamic C-built descriptions and XML files.

Risks:
- `target_desc::operator==` compares only `arch`, `osabi`, and `features`; visible code ignores `compatible` and `properties`, so equality/self-checks may not detect mismatches there.
- `tdesc_find_type` searches only register-associated types cached in `arch_regs`; type lookup depends on registration order and prior register association.
- Several paths `internal_error` on duplicate properties/compatible arches or unknown type kinds, so malformed descriptions fail hard rather than degrade.
- `print_c_feature` rejects non-monotonic explicit `regnum` use, even for some logically valid XML orders.

Study notes:
- The type-conversion visitor is the core of how XML-described registers gain printable GDB types.
- `tdesc_use_registers` has a two-stage numbering model: architecture-fixed assignments first, unknown-register callback second, sequential fill last.
- CLI commands operate on the inferior’s raw fetched `tdesc`, not necessarily only the accepted current-architecture description.
