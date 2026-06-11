# Research: sources/binutils-gdb/bfd/elf-attrs.c

Source group: `group-000097-caa1ad1d4f07`
Grouped report: `Docs/researches/groups/group-000097-caa1ad1d4f07_research.md`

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
