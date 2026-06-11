# Research: sources/binutils-gdb/gdb/gdbtypes.c

Source group: `group-000311-2684232dd854`
Grouped report: `Docs/researches/groups/group-000311-2684232dd854_research.md`

## `sources/binutils-gdb/gdb/gdbtypes.c`
Purpose: core implementation of GDB’s internal type system. This file allocates types, creates qualified/pointer/reference/function/array/range/set/vector/fixed-point variants, resolves typedefs and opaque types, resolves DWARF-driven dynamic types, computes alignments/bounds, performs type comparison, and implements overload-ranking logic.

Important symbols/configuration:
- Global policy/debug flags: `opaque_type_resolution`, `overload_debug`, `strict_type_checking`, exposed via `INIT_GDB_FILE`.
- Overload ranking constants: `EXACT_MATCH_BADNESS`, `INTEGER_PROMOTION_BADNESS`, `VOID_PTR_CONVERSION_BADNESS`, `INVALID_CONVERSION`, etc., plus `sum_ranks`, `compare_ranks`, `compare_badness`, `rank_function`, `rank_one_type`.
- Float format tables: `floatformats_ieee_*`, `floatformats_i387_ext`, `floatformats_bfloat16`, etc. These map endianness to `floatformat` descriptors for builtin floating types.
- Allocation/building primitives:
  - `type_allocator::{new_type, copy_type, arch}`
  - `set_type_code`, `alloc_type_instance`, `smash_type`
  - `make_pointer_type`, `make_reference_type`, `create_function_type`
  - qualification helpers: `make_qualified_type`, `make_type_with_address_space`, `make_cv_type`, `make_restrict_type`, `make_atomic_type`
- Structural mutation/copy:
  - `replace_type`, `copy_type_recursive`, `copy_dynamic_prop_list`
  - `smash_to_methodptr_type`, `smash_to_method_type`
- Dynamic type machinery:
  - `is_dynamic_type`, `cannot_print_offsets`
  - `resolve_dynamic_type_internal`, `resolve_dynamic_range`, `resolve_dynamic_array_or_string`, `resolve_dynamic_struct`, `resolve_dynamic_union`, `resolve_dynamic_field`
  - dynamic property accessors `type::dyn_prop`, `add_dyn_prop`, `remove_dyn_prop`
- Type queries/helpers: `check_typedef`, `types_equal`, `types_deeply_equal`, `type_align`, `type_byte_order`, `get_discrete_*_bound`, `update_static_array_size`, `get_vptr_fieldno`, `is_fixed_point_type`.
- Builtin-type construction: `create_gdbtypes_data` fills `builtin_type` for a `gdbarch`.

Dependencies:
- Heavy coupling to symbol/type infrastructure: `symtab`, `symfile`, `objfiles`, `gdbtypes.h`, `value`, `language`, `cp-abi`, `cp-support`, `rust-lang`, `ada-lang`, `f-lang`, `floatformat`, `gmp-utils`.
- Dynamic resolution depends directly on DWARF readers/evaluators (`dwarf2/loc.h`, `dwarf2/read.h`, `dwarf2_evaluate_property`, field-location batons).
- Architecture-dependent behavior is routed through `gdbarch` hooks for pointer size, byte order, type alignment, address-class mapping, builtin format tables, etc.

Integration role:
- This is the implementation backbone behind nearly every type object GDB manipulates: parsed symbols, builtin language types, runtime values, ABI-specific method pointers, and dynamically described Fortran/Ada/Rust/DWARF types.
- `check_typedef` is a key gateway: it strips typedefs, resolves opaque/stub types when allowed, preserves qualifiers/address-space flags, and updates cached lengths.
- Dynamic type resolution bridges symbolic type descriptions and concrete runtime object state, using frame/address/value context to compute array bounds, struct field positions, discriminated union/variant membership, and data locations.
- `create_gdbtypes_data` seeds per-architecture canonical builtin types, which the rest of GDB reuses for symbol synthesis and expression evaluation.
- Overload ranking logic feeds C++ expression resolution and depends on both type comparison and language-conversion heuristics.

Risks:
- `check_typedef` is high-impact and stateful: it may mutate types in place, perform symbol lookups, and depends on objfile lifetime rules. Cross-objfile replacement is carefully avoided; violating those ownership assumptions would leave dangling references.
- Dynamic type resolution contains language-specific hacks, especially Fortran array/string handling (`fortran_adjust_dynamic_array_base_address_hack`, dynamic rank/string descriptor special case). This area is likely fragile and ABI/debug-info sensitive.
- Array/range size logic must handle empty Ada arrays, negative Fortran strides, byte-vs-bit stride conversions, and dynamic allocation/association state. Small mistakes here would corrupt lengths and indexing.
- `types_equal` is intentionally shallow for many kinds, while `types_deeply_equal` is recursive/worklist-based. Callers must choose correctly.
- The file mixes pure type constructors with mutation helpers (`smash_*`, `replace_type`), which makes aliasing/variant-chain semantics subtle.

Study notes:
- Read in this order for comprehension: `type_allocator`/constructors -> `make_qualified_type` -> `check_typedef` -> array/range helpers -> dynamic type resolution -> type comparison -> overload ranking.
- Pay attention to ownership: objfile-owned types use objfile obstacks and can carry dynamic props; architecture-owned copies are used to detach from objfile lifetime.
- The dynamic-property model (`dynamic_prop`, `dynamic_prop_list`, `DYN_PROP_*`) is the conceptual center for DWARF-driven “late-bound” typing.
- `recursive_dump_type` is useful as a map of what GDB considers part of a type’s observable internal state.
