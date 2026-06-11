# Research: sources/binutils-gdb/bfd/elf-bfd.h

Source group: `group-000097-caa1ad1d4f07`
Grouped report: `Docs/researches/groups/group-000097-caa1ad1d4f07_research.md`

## `sources/binutils-gdb/bfd/elf-bfd.h`

Purpose: master ELF backend header for BFD. In this subset, its most relevant role is declaring the backend hooks, per-BFD storage, macros, and exported prototypes that make object attributes part of the generic ELF object/link model.

Important symbols/configuration related to attributes:
- `struct elf_backend_data` is the integration point. Attribute-specific fields include:
  - `obj_attrs_vendor`, `obj_attrs_section`, `obj_attrs_section_type`
  - `default_obj_attr_version`
  - `obj_attrs_version_dec`, `obj_attrs_version_enc`
  - `obj_attr_v2_known_subsections`, `obj_attr_v2_known_subsections_size`
  - `translate_gnu_props_to_obj_attrs`, `translate_obj_attrs_to_gnu_props`
  - `obj_attr_v2_default_value`, `obj_attr_v2_tag_merge`
  - `obj_attrs_order`, `obj_attrs_handle_unknown`
  - `setup_object_attributes`
- `struct elf_obj_tdata` stores both legacy and v2 attribute state:
  - `obj_attr_version`
  - `known_obj_attributes[2][NUM_KNOWN_OBJ_ATTRIBUTES]`
  - `other_obj_attributes[2]`
  - `obj_attr_subsections`
  - `properties` for GNU properties, which the v2 code cross-translates with.
- Convenience macros expose this storage: `elf_obj_attr_version`, `elf_known_obj_attributes`, `elf_other_obj_attributes`, `elf_obj_attr_subsections`, `elf_properties`, `elf_obj_object_attributes`.
- Public/protected declarations for the implementation in `elf-attrs.c` are near the end, including size/serialization helpers, parse/copy/cleanup functions, merge/setup entrypoints, and linked-list operation prototypes for v2 nodes.

Dependencies and integration role:
- Includes `elf-attrs.h`, so the generic ELF backend sees the v2 type system directly.
- Connects object attributes to the broader linker/backend infrastructure: `bfd_link_info`, section headers, output section bookkeeping, GNU properties, and target-specific ELF hooks.
- Makes v2 list operations part of the ABI of this subsystem through `LINKED_LIST_*_PROTOTYPE` declarations.

Risks:
- The header is a very dense contract surface; backend misconfiguration of any object-attribute hook or metadata field can break parse, merge, or emission in ways that appear as generic linker failures.
- `obj_attr_version` and subsection storage live alongside many unrelated ELF features inside `elf_obj_tdata`; lifecycle bugs can arise if cleanup/copy paths miss the attribute fields.
- Conditional compilation around `OBJ_MAYBE_ELF_ATTRIBUTES` means some builds may stub out parts of the interface.

Study notes:
- For attribute work, focus on three places in this header: `elf_backend_data`, `elf_obj_tdata`, and the exported prototypes/macros.
- The generic implementation is intentionally backend-driven: this header shows that subsection identity, defaults, merge semantics, translation, and section naming are all target policy, not hardcoded generic ELF behavior.
