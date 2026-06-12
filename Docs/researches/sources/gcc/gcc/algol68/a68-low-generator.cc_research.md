# Research: sources/gcc/gcc/algol68/a68-low-generator.cc

## Purpose
`a68-low-generator.cc` lowers Algol 68 generators into explicit storage allocation and initialization code. It knows how to allocate and fill scalars, structs, unions, rows, strings, and recursively nested row-containing modes on either stack or heap.

## Important APIs and data structures
- Core recursive worker: `fill_in_buffer`.
- Allocation front-ends: `gen_mode`, `a68_low_generator`, `a68_low_gen`.
- Bound collection helpers: `collect_bounds`, `collect_declarer_bounds_1`, `collect_declarer_bounds`.
- `allocator_t`: callback selecting `a68_lower_malloc` or `a68_lower_alloca`.
- Row helpers: `a68_multiple_compute_strides`, `a68_row_value`, `a68_row_elements_type`.
- Buffer initialization relies on raw pointer arithmetic, `INDIRECT_REF`, `POINTER_PLUS_EXPR`, and builtin `memset`.

## Control flow
- `a68_low_generator` first handles a special recursive-indicant case: it synthesizes a local generator function, lowers the recursive allocation inside that function, then immediately calls it so self-referential modes can be generated safely.
- For ordinary cases it collects declarer bounds once, creates an iterator over the saved bound-expression statement list, and calls `gen_mode`.
- `gen_mode` allocates a buffer for the static part and delegates recursive initialization to `fill_in_buffer`.
- `fill_in_buffer` branches by mode family:
- simple scalars/refs: write skip directly.
- non-row-containing aggregates: bulk zero with `memset`.
- strings: write an empty descriptor with `1:0` bounds, null elements, zero size.
- rows: consume formal bounds, compute element count and strides, patch the descriptor, allocate the elements buffer, then either bulk-initialize simple elements or recurse over each element in a generated loop.
- structs: recurse field-by-field using field byte offsets.
- unions: mark overhead as uninitialized (`-1` in `sizetype`).
- `collect_declarer_bounds` caches the elaboration of bound expressions in `CDECL(p)` so shared declarers evaluate bounds once even across multiple generators.

## Dependencies
- GCC tree pointer arithmetic, statement-list, and builtin-call support.
- `a68.h` for mode predicates, skip values, allocators, row utilities, temporary creation, and parse-node annotations.

## Integration points
- Called from declaration lowering when variables need generated storage.
- Shares row layout conventions with `a68-low-moids.cc` and `a68-low-multiples.cc`.
- Recursive generator synthesis uses the same function-range machinery as routine lowering elsewhere in the front end.

## Risks
- Recursive indicant handling always falls back to heap allocation, explicitly trading semantics simplicity for cost.
- The file manually patches row descriptors using pointer-sized increments; any descriptor layout drift in mode lowering will break initialization.
- Cached bounds in `CDECL(declarer)` assume declarers are reused safely in the same semantic sense; incorrect reuse would repeat stale bound expressions.
- Deeply nested row generators can produce large generated loops and heavy stack allocation when `alloca` is selected.

## Test/build signals
- Assertions and `gcc_unreachable` cover unsupported mode paths.
- A good integration signal is that row descriptors produced here are later consumable by row slicing/bounds helpers without mismatched offsets.
- Recursive-mode generation is a specific build/runtime signal because it exercises synthesized helper functions and delayed self-reference handling.
