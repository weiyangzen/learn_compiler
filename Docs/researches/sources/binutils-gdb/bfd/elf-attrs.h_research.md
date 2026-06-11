# Research: sources/binutils-gdb/bfd/elf-attrs.h

Source group: `group-000097-caa1ad1d4f07`
Grouped report: `Docs/researches/groups/group-000097-caa1ad1d4f07_research.md`

## `sources/binutils-gdb/bfd/elf-attrs.h`

Purpose: public/internal type layer for object attributes v2. It defines the version enum, subsection/attribute data model, status enums, known-subsection metadata, and merge-result contract used by backends and `elf-attrs.c`.

Important symbols/configuration:
- Version model: `obj_attr_version_t` distinguishes none, unsupported, v1, v2.
- Encoding model: `obj_attr_encoding_v2_t` plus `obj_attr_encoding_v2_from_u8` / `obj_attr_encoding_v2_to_u8`. The wire encoding stores `ULEB128` as `0` and `NTBS` as `1`, while the enum values are offset by one.
- Core v2 containers:
  - `obj_attr_v2_t`: tag, union value, status, doubly-linked pointers.
  - `obj_attr_subsection_v2_t`: name, scope, optionality, encoding, status, list size, doubly-linked subsection pointers, attribute list head/tail.
  - `obj_attr_subsection_list_t`: top-level subsection list head/tail/size.
- Registry types: `obj_attr_info_t` and `known_subsection_v2_t` define backend/GNU-known subsection schemas and default values.
- Merge API: `obj_attr_v2_merge_result_t` with `merge`, merged value, and explicit reason enum (`OK`, `SAME_VALUE_AS_REF`, `UNSUPPORTED`, `ERROR`).
- Exposed reusable policy: `_bfd_obj_attr_v2_merge_AND`.

Dependencies and integration role:
- Includes `hidden.h` and relies on BFD-visible types like `bfd` and `bfd_link_info` through declarations used by backends.
- This header is the contract between generic object-attribute logic and backend-specific code registered in `elf_backend_data`.
- It models subsections and attributes as mutable linked lists, matching the generic merge/sort helpers declared later in `elf-bfd.h`.

Risks:
- The ownership rule is strict but easy to miss: `string` and subsection `name` must be freeable heap storage, not literals.
- The encoding conversion macros are non-obvious and depend on enum ordering; changing enum values would silently break wire conversion.
- `known_subsection_v2_t` assumes sorted known attributes/subsections for early-exit lookups in the implementation.

Study notes:
- This file is small but defines the mental model for v2: “section -> subsection list -> attribute list,” with per-node status used to defer pruning.
- The merge-result reason enum is essential for understanding why many merge paths do not treat “no write-back needed” as an error.
