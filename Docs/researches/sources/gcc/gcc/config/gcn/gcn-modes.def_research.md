# Research: sources/gcc/gcc/config/gcn/gcn-modes.def

## Purpose
This file declares the machine modes used by the GCN backend: half precision plus a large family of native and artificial vector modes, along with explicit alignment adjustments for each vector width/type combination.

## Important APIs/data structures
- `FLOAT_MODE (HF, 2, 0)` introduces half precision.
- `ADJUST_FLOAT_FORMAT (HF, &ieee_half_format)` binds HF to IEEE half format.
- Native vector modes for 64 lanes: `V64QI`, `V64HI`, `V64SI`, `V64DI`, `V64TI`, `V64HF`, `V64SF`, `V64DF`.
- Artificial vector modes for 32/16/8/4/2 lanes across integer and floating types.
- `ADJUST_ALIGNMENT` entries define per-mode alignment, generally equal to scalar element size rather than the full vector size.

## Control flow
This file is purely declarative and is included by GCC’s mode-generation machinery:
- Mode-generation passes expand each `FLOAT_MODE` and `VECTOR_MODE` invocation into mode tables and predicates.
- Later layout code consults the `ADJUST_ALIGNMENT` directives to decide data alignment for these modes.
- The comments indicate that non-64-lane vector modes are “artificial” fallbacks used where native masking support is incomplete.

## Dependencies
- Requires GCC mode-definition infrastructure and standard format symbols like `ieee_half_format`.
- Consumed by the GCN backend and any generic code that reasons about available machine modes.

## Integration points
- Feeds instruction selection, register-mode legality, vector lowering, builtin typing, and data-layout logic for the GCN backend.
- The artificial vector modes provide compatibility paths for operations that cannot yet use full native vector masking behavior.

## Risks
- Mode definitions are foundational; removing or renaming one would break machine descriptions, builtins, or predicates compiled against those modes.
- Alignment choices are intentionally small for vector units; changing them would alter ABI/layout and could degrade codegen or correctness.
- Artificial modes can mask backend limitations, so their presence may hide incomplete native support paths.

## Test/build signals
- Backend builds and generated mode tables are the first validation layer.
- Vector codegen tests, especially around masked operations and aggregate layout, are needed to confirm both native and artificial modes behave as intended.
