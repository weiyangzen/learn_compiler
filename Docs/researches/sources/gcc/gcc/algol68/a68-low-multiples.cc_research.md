# Research: sources/gcc/gcc/algol68/a68-low-multiples.cc

## Purpose
`a68-low-multiples.cc` implements the runtime-facing representation and operations for Algol 68 multiples: rows, strings, bounds, strides, slicing, copying, rows-descriptor views, dimension checks, bounds checks, and heap allocation of row descriptors.

## Important APIs and data structures
- Descriptor accessors/mutators: `a68_multiple_dimensions`, `a68_multiple_num_elems`, `a68_multiple_elements_size`, `a68_multiple_lower_bound`, `a68_multiple_upper_bound`, `a68_multiple_stride`, `a68_multiple_elements`, plus corresponding setters.
- Constructor helpers: `a68_get_multiple_skip_tree`, `a68_row_value_raw`, `a68_row_value`, `a68_row_malloc`.
- Layout computation: `a68_multiple_compute_strides`.
- Access and copying: `a68_multiple_slice`, `a68_multiple_copy_elems`.
- Lightweight `ROWS` support: `a68_rows_value`, `a68_rows_dim`, `a68_rows_lower_bound`, `a68_rows_upper_bound`.
- Runtime validation helpers: `a68_multiple_single_bound_check`, `a68_rows_dim_check`, `a68_multiple_dim_check`, `a68_multiple_bounds_check`, `a68_multiple_bounds_check_equal`.
- Core data structure is the row descriptor established in `a68-low-moids.cc`: triplet array plus element pointer and element-buffer byte size.

## Control flow
- Accessors are mostly structured `COMPONENT_REF` builders over the row descriptor.
- `a68_row_value` computes per-dimension strides from bounds and element size, then builds a constructor for the whole descriptor.
- `a68_multiple_slice` saves the multiple and indexes, optionally accumulates runtime bounds checks, computes a byte offset as a dot product of adjusted indexes and strides, and returns either the addressed element or its address when slicing a name.
- `a68_multiple_copy_elems` recursively emits nested loops over each dimension, computing `to` and `from` offsets and copying inner elements one by one.
- `a68_rows_value` exposes only descriptor metadata for operations like `LWB`, `UPB`, and `ELEMS`.
- Validation helpers wrap comparisons in short-circuit expressions that call runtime error libcalls when checks fail.
- `a68_row_malloc` heap-allocates descriptor storage, stores a constructed descriptor into it, and yields the pointer.

## Dependencies
- GCC tree arithmetic, constructor, pointer, and statement-building APIs.
- `a68.h` for runtime-libcall creation, allocation helpers, row-type predicates, mode/type mapping, and temporary/range helpers.

## Integration points
- Used by clause, coercion, generator, and hole-lowering code whenever row descriptors are created or consumed.
- Depends on row and triplet layouts defined in `a68-low-moids.cc`.
- Runtime checks integrate with Algol runtime routines such as `A68_LIBCALL_ARRAYBOUNDS`, `A68_LIBCALL_ARRAYDIM`, and mismatch/bound-specific variants.

## Risks
- The file assumes column/lexicographic layout semantics encoded through explicit stride math; any mismatch with parser/runtime expectations will misindex data.
- Copying of trimmed or overlapping multiples is noted with `XXX` comments, and the current implementation copies element-by-element without a proven overlap strategy.
- Bounds checking is optional and emitted into expression trees; disabled checks remove a major safety net for descriptor corruption.

## Test/build signals
- Numerous `gcc_assert`s verify descriptor-type expectations.
- Runtime libcall insertion provides strong behavioral signals for out-of-bounds and dimension-mismatch tests.
- Correctness is visible when generated row descriptors interoperate across slicing, widening, collateral displays, and string ABI helpers.
