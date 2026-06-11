## `sources/binutils-gdb/bfd/elf-attrs.c`

Purpose: implements ELF object attributes end-to-end in BFD, covering v1 and the newer subsection-based v2 format: size calculation, serialization, parsing, copying, cleanup, and linker-time merge/setup. The large design comment is important: v2 link handling is explicitly a 3-phase pipeline of parse/normalize, reduce/merge, then prune/serialize.

Important symbols and flow:
- Versioning and wire helpers: `_bfd_obj_attrs_version_dec`, `_bfd_obj_attrs_version_enc`, `uleb128_size`, `write_uleb128`, `read_ntbs`.
- v1 handling is vendor/tag oriented: `vendor_obj_attrs_v1_size`, `oav1_write_section`, `oav1_parse_section`, `bfd_elf_new_obj_attr`, `bfd_elf_add_obj_attr_*`.
- v2 handling is subsection/list oriented: `oav2_subsection_size`, `oav2_write_section`, `oav2_parse_subsection`, `oav2_parse_section`, `bfd_elf_obj_attr_v2_init`, `_bfd_elf_obj_attr_v2_copy`, `_bfd_elf_obj_attr_subsection_v2_free`.
- Link-time setup and merge entrypoint: `_bfd_elf_link_setup_object_attributes`. It finds a representative input BFD, merges command-line “frozen” config plus all relevant input objects, prunes non-OK items, then swaps the final subsection list into `info->output_bfd`.
- Merge core: `oav2_merge_one`, `oav2_subsections_merge_frozen`, `oav2_subsections_merge`, `handle_optional_subsection_merge`, `oav2_attr_merge`. Merge policy is backend-extensible via `obj_attr_v2_tag_merge`; generic testing-only policies exist for `gnu_testing_*` subsections (`AND`, `OR`, `ADD`).
- Validation/pruning: `oav2_file_scope_merge_subsections` deduplicates within one file; `oav2_subsections_mark_unknown` and `oav2_prune_nok_attrs` turn unknown/corrupt/unsupported content into dropped output.

Dependencies and integration role:
- Heavy dependency on `elf_backend_data` hooks from `elf-bfd.h`: section name/type, vendor name, default version, known subsection registry, translation to/from GNU properties, default value callback, merge callback, unknown-attribute handling.
- Uses linked-list macros from `doubly-linked-list.h`; ordering is central because many merge paths assume sorted subsection names and sorted tag numbers.
- Bridges object attributes and GNU properties in both directions via `oav2_translate_gnu_props_to_obj_attrs` and `oav2_translate_obj_attrs_to_gnu_props`, so attributes participate in the broader ELF property merge even if only one representation is present on input.

Risks:
- Correctness depends on sorted lists and matching subsection parameters; many routines assume prior normalization.
- Memory ownership is manual and mixed: v1 strings are BFD-allocated, v2 strings are heap-allocated and freed explicitly. `oav2_assign_value` exists to avoid leaks on NTBS replacement.
- Unknown/unsupported data is often preserved temporarily then pruned by status, so debugging requires tracking status transitions rather than just presence in lists.
- Parsing is defensive but complex; malformed lengths, unterminated strings, or bad encoding/comprehension values are fatal parse errors.
- Merge semantics for required subsections are currently “perfect match” rather than policy-driven; future required-subsection diversity would require refactoring.

Study notes:
- Read this file in three slices: wire format I/O, in-memory list utilities, then linker merge pipeline.
- The GNU testing namespace is not production ABI logic; it exists to exercise generic merge behavior and unknown-tag pruning.
- A subtle detail: `_bfd_elf_link_setup_object_attributes` reuses an input BFD as the merge accumulator, then swaps the finished subsection list into the output BFD rather than constructing the final list directly on output.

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
