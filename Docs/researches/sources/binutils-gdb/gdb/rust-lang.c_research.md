# Research: sources/binutils-gdb/gdb/rust-lang.c

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/rust-lang.c`
- Purpose: core Rust language support for GDB: type classification, slice/enum interpretation, Rust-specific value printing, type printing, primitive type registration, symbol lookup behavior, and evaluation of Rust expression ops declared in `rust-exp.h`.
- Important symbols/configuration:
  - Type predicates/helpers: `rust_tuple_type_p`, `rust_tuple_struct_type_p`, `rust_slice_type_p`, `rust_range_type_p`, `rust_inclusive_range_type_p`, `rust_u8_type_p`, `rust_chartype_p`, `rust_enum_p`, `rust_empty_enum_p`, `rust_enum_variant`.
  - Slice machinery: `rewrite_slice_type`, `convert_slice`, `rust_array_like_element_type`, `rust_slice_type`, `rust_slice_to_array`.
  - Trait-object handling: `rust_get_trait_object_pointer` rewrites fat pointer values using `SYMBOL_RUST_VTABLE`.
  - Printing: `rust_wchar_printer`, `rust_language::printstr`, `value_print_inner`, `value_print`, `val_print_slice`, `val_print_struct`, `print_enum`, `print_type`.
  - Expression op evaluation implementations in `namespace expr`: range construction, Rust indexing/slicing, dereference, tuple-field access, struct field access, aggregate init, Rust method-call lookup.
  - Language registration: `language_arch_info` adds Rust primitive types and `&str`.
- Dependencies/integration:
  - Deeply integrated with GDB type/value APIs (`struct type`, `value`, `resolve_dynamic_type`, `value_struct_elt`, `value_at_lazy`, `type_print`, `generic_value_print`, `call_function_by_hand`).
  - Depends on Rust DWARF conventions being approximated by name/shape heuristics rather than explicit Rust metadata.
  - Works with parser-created ops from `rust-exp.h`.
- Risks:
  - Many Rust concepts are inferred heuristically from type names/field names (`"&str"`, `"data_ptr"/"length"`, `"::Range"`, tuple fields named `"__0"`/`"0"`), so compiler/debug-info changes can break behavior.
  - Method call support is intentionally approximate: deref semantics are not fully implemented and method lookup is simple `Type::method` symbol lookup.
  - Slice conversion allocates inferior memory for synthesized range/slice/aggregate values; debugger-side synthetic values depend on target memory operations.
  - Some semantics are explicitly incomplete or approximate, e.g. aggregate copy semantics and pointer/reference distinction in type printing.
- Study notes:
  - `convert_slice` is central: Rust unsized/fat-pointer slice values are normalized into array-like `value`s so the generic printer/evaluator can reuse existing machinery.
  - `value_print_inner` contains most user-visible Rust formatting behavior, including `b"..."`, `&str`, unit `()`, enums, tuple structs, and empty arrays.
