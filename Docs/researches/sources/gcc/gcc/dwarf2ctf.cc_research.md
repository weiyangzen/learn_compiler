# Research: sources/gcc/gcc/dwarf2ctf.cc

## Purpose

This file converts GCC-generated DWARF DIEs into CTF type and variable/function records, with optional BTF-oriented annotation handling layered on top. It acts as the implementation behind GCC's CTF/BTF debug backend and uses DWARF as the authoritative intermediate representation rather than rebuilding type information from frontend trees.

## Important APIs and Data Structures

- Exported backend hooks:
  - `ctf_do_die`
  - `ctf_debug_init`
  - `ctf_debug_early_finish`
  - `ctf_debug_finish`
  - Location wrappers `ctf_get_die_loc_file`, `ctf_get_die_loc_line`, `ctf_get_die_loc_col`
- Synthetic DIE anchors used for missing or unrepresentable types:
  - `ctf_void_die`
  - `ctf_array_index_die`
  - `ctf_unknown_die`
- Core helper routines:
  - `ctf_get_AT_type` substitutes `ctf_void_die` when GCC omits `DW_AT_type` for `void`.
  - `ctf_get_AT_data_member_location` normalizes multiple DWARF member-location encodings into a bit offset.
  - `ctf_die_bitsize` abstracts byte-size vs bit-size attributes.
  - `gen_ctf_type` is the central dispatcher for DWARF tag to CTF type translation.
- Main type generators:
  - `gen_ctf_base_type`
  - `gen_ctf_pointer_type`
  - `gen_ctf_array_type` and recursive `gen_ctf_subrange_type`
  - `gen_ctf_typedef`
  - `gen_ctf_modifier_type`
  - `gen_ctf_sou_type`
  - `gen_ctf_function_type`
  - `gen_ctf_enumeration_type`
- Annotation helpers for BTF-oriented metadata:
  - `handle_ctf_type_tags`
  - `gen_ctf_decl_tags`
  - `gen_ctf_decl_tags_for_var`

The file leans on container types and constructors from `ctfc.h` such as `ctf_container_ref`, `ctf_dtdef_ref`, `ctf_dvdef_ref`, `ctf_add_integer`, `ctf_add_sou`, `ctf_add_function`, `ctf_add_decl_tag`, and related lookup helpers.

## Control Flow

Initialization begins in `ctf_debug_init`. It calls `ctf_init()` and constructs synthetic DIEs that stand in for `void`, implicit array index types, and a generic unknown type.

Per-DIE traversal is driven by `ctf_do_die`. For `DW_TAG_variable` it emits a variable record and stops descending. For `DW_TAG_subprogram` it emits a function record and stops descending. For all other DIEs it calls `gen_ctf_type`; the boolean return tells the caller whether child traversal should continue when the current DIE did not itself yield a CTF record.

`gen_ctf_type` is the main dispatcher. It first checks container-level deduplication with `ctf_type_exists`, then maps recognized DWARF tags to specialized generators. Unsupported-but-recognized type forms generally fall back to `gen_ctf_unknown_type`, while truly unrecognized DIEs return `NULL` so traversal can continue.

Struct/union generation in `gen_ctf_sou_type` is the most involved path. It emits a forward type for incomplete declarations, otherwise creates the aggregate record, iterates children, recursively generates each member type, wraps bit-fields in CTF slices when representable, adds members at computed offsets, and attaches declaration tags for BTF if present.

Function generation in `gen_ctf_function_type` is a two-pass process: first count formal parameters and varargs, then create the function type, then revisit children to append argument types and declaration tags. Variable and global-function emission (`gen_ctf_variable`, `gen_ctf_function`) reuse that type-generation pipeline and then add top-level records to the translation unit container.

Finalization is split. `ctf_debug_early_finish` emits the collected CTF output if enabled, then either finalizes the CTF container directly or hands off to BTF translation and possibly immediate `btf_finish()` for LTO. `ctf_debug_finish` performs late BTF finishing for non-LTO builds.

## Dependencies

- GCC DWARF infrastructure from `dwarf2out.h`:
  - DIE traversal, attribute reads, synthetic DIE creation, and base-type lookup.
- CTF container layer from `ctfc.h`:
  - type/variable creation, deduplication, output, and finalization.
- Target/debug configuration from `target.h` and `dwarf2ctf.h`.
- Global GCC type nodes such as `integer_type_node`, `float_type_node`, `double_type_node`, and `long_double_type_node` are used to classify DWARF floating and complex encodings.
- BTF integration is feature-gated through helper predicates and finish routines such as `btf_debuginfo_p`, `btf_early_finish`, and `btf_finish`.

## Integration Points

- The header comment and exported functions position this file as the DWARF-side adapter for both CTF and BTF generation.
- `ctf_do_die` is meant to be called by the generic DWARF traversal in GCC, not by an independent scanner.
- The location wrapper functions are explicitly for `ctfc.cc`, allowing downstream CTF/BTF consumers to fetch source location data indirectly through stored DIE references.
- The implementation uses BTF-specific annotations encoded as chained `DW_AT_GNU_annotation` DIEs, translating them into CTF/BTF type tags and decl tags when `btf_debuginfo_p()` is true.

## Risks

- Representation gaps are explicit. Unsupported floats, large bit-fields, vector types, some reference types, and other non-CTF constructs degrade to `NULL` or `CTF_K_UNKNOWN`, which preserves traversal but loses fidelity.
- Array encoding has a hard limit at `UINT32_MAX` elements because `ctf_arinfo_t.ctr_nelems` is 32-bit.
- Bit-field handling depends on endianness-sensitive DWARF interpretation and on small slice width/offset limits; larger cases are downgraded to unknown type.
- `gen_ctf_variable` deliberately postpones updating the global-object count because later preprocessing may drop emitted variable records, indicating prior correctness issues around premature accounting.
- Annotation handling assumes GNU annotation chains carry exact names like `btf_type_tag` and `btf_decl_tag`; malformed annotations are effectively ignored.

## Test and Build Signals

- The file includes `gt-dwarf2ctf.h`, which signals GCC garbage-collection integration for the synthetic DIE globals.
- Comments mention known problem reports and representation limits, for example `[PR105089]` and `TBD_CTF_REPRESENTATION_LIMIT`, which are maintenance signals for edge-case behavior.
- There are multiple `gcc_assert`, `gcc_unreachable`, and feature-flag branches (`ctf_debug_info_level`, `btf_debuginfo_p`, `flag_lto`, `in_lto_p`) showing that correctness is enforced through internal invariants plus configuration-sensitive output paths.
- No standalone tests are embedded in the file; the strongest in-source verification signals are deduplication checks, assertions, and the split early/late output sequencing for CTF vs BTF.
