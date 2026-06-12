# Research: sources/gcc/gcc/algol68/a68-low-moids.cc

## Purpose
`a68-low-moids.cc` lowers Algol 68 modes (`MOID_T`) into GCC tree types. It defines how standard scalar modes, refs, flex modes, structs, unions, procedures, rows, and the special `ROWS` descriptor mode are represented in GENERIC, and it completes incomplete/self-referential types after an initial pass.

## Important APIs and data structures
- Internal lowering entry point: `a68_lower_mode`.
- Public pass driver: `a68_lower_moids`.
- Representation helpers:
- `lower_standard_mode`, `lower_ref_mode`, `lower_flex_mode`, `lower_proc_mode`.
- `lower_struct_mode`, `lower_union_mode`, `lower_row_mode`, `lower_rows_mode`.
- `lower_hip_mode` for `NIL`.
- Support helpers: `build_stub_type_decl`, `chain_struct_fields`, `finish_incomplete_fields`, `a68_triplet_type`, `a68_row_elements_pointer_type`, `a68_row_elements_type`.
- Key representations:
- structs as `RECORD_TYPE`.
- unions as a wrapper `RECORD_TYPE` with `overhead%` plus nested `UNION_TYPE value%`.
- rows as descriptors holding `triplets%`, `elements%`, and `elements_size%`.
- `ROWS` as a lightweight descriptor with dimension and triplet pointer only.

## Control flow
- `a68_lower_mode` first returns cached `CTYPE(m)` when available, then dispatches by mode kind, following equivalence chains before creating fresh types.
- Struct and union lowering allocate incomplete GCC aggregate types first so recursive/self-referential fields can point at them, then attach fields and lay out what is currently complete.
- Procedure lowering creates an incomplete `FUNCTION_TYPE`, immediately wraps it in a pointer type for recursive references, then fills in argument and result types.
- Row lowering creates a static descriptor type parameterized by compile-time dimension count.
- `a68_lower_moids` runs three finishing passes after initial lowering:
- attempt to relayout incomplete aggregate fields using stored forward references,
- force layout of any remaining incomplete union/struct types,
- assert that every lowered mode now has a complete type.

## Dependencies
- GCC aggregate-type construction and layout APIs such as `layout_type`, `layout_decl`, `compute_record_mode`, `finish_builtin_struct`, and `rest_of_type_compilation`.
- `a68.h` for mode predicates, field packs, scalar type globals, `CTYPE` storage, and annotation flags like `A68_STRUCT_TYPE_P`, `A68_UNION_TYPE_P`, `A68_ROW_TYPE_P`, and `A68_TYPE_HAS_ROWS_P`.

## Integration points
- This file defines the physical data layout consumed by nearly every other lowering file.
- Debug-info integration happens here through stub type declarations and `rest_of_type_compilation`.
- Row/union helper files assume the exact field order and names established here.

## Risks
- Many downstream files assume specific field ordering and names (`overhead%`, `value%`, `triplets%`, `elements%`, `elements_size%`, `"re"` in complex records), so representation drift here is high impact.
- Recursive aggregate completion depends on `TYPE_FORWARD_REFERENCES` bookkeeping; mistakes there can leave incomplete types or mislaid-out fields.
- Some modes intentionally collapse to `VOID` or `ROWS` for intermediate parser artifacts, so incorrect retention of `SERIES_MODE`/`STOWED_MODE` could hide semantic bugs.

## Test/build signals
- The file is assertion-heavy and ends with a full completeness sanity check across all modes.
- Successful aggregate layout and debug-stub emission are major build signals.
- If later row/union operations fail, this file is the first place to check because it defines the underlying descriptor shapes.
