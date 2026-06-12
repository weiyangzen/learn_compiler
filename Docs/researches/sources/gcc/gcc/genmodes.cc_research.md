# Research: sources/gcc/gcc/genmodes.cc

## Purpose
`genmodes.cc` generates GCC machine-mode metadata: the `machine_mode` universe itself, the per-mode property tables, inline helpers, and runtime adjustment hooks used by the backend. It is the generator that turns declarative mode descriptions from `machmode.def` and related macros into compiled tables such as names, classes, sizes, precisions, widenings, component relationships, masks, alignments, and format descriptors.

## Important APIs/data structures
The primary in-memory model is `struct mode_data`, which records a mode’s identity (`name`, `cl`), sizing (`precision`, `bytesize`, `alignment`), composition (`component`, `ncomponents`, `contained`, `complex`, `wider`), fixed-point metadata (`ibit`, `fbit`), dynamic-adjustment flags, and optional `__intN` mapping.

Runtime-adjustment requests are represented by `struct mode_adjust`, grouped in linked lists such as `adj_nunits`, `adj_bytesize`, `adj_alignment`, `adj_format`, `adj_ibit`, `adj_fbit`, and `adj_precision`.

Global registries include:

- `modes[MAX_MODE_CLASS]` and `n_modes[MAX_MODE_CLASS]` for class-clustered storage.
- `modes_by_name`, a hash table used by `find_mode`/`new_mode`.
- `void_mode`, captured specially from `MODE_RANDOM` / `VOID`.

Important constructor and processing helpers include `new_mode`, `new_adjust`, `complete_mode`, `complete_all_modes`, `make_complex_modes`, `make_vector_modes`, `make_vector_bool_mode`, `calc_wider_mode`, `emit_mode_adjustments`, and the large family of `emit_*` routines.

## Control flow
The file has four broad phases.

First, definition capture: `create_modes()` includes `machmode.def`, whose macros expand into calls like `make_int_mode`, `make_float_mode`, `make_partial_integer_mode`, `make_vector_mode`, `make_special_mode`, `make_complex_modes`, and `new_adjust`. This builds the raw `mode_data` graph and records any target-specified adjustments.

Second, validation/completion: `complete_all_modes()` walks every mode and `complete_mode()` infers missing derived properties, checks class-specific field requirements, computes default alignments, and links container relationships back through `contained`.

Third, ordering: `calc_wider_mode()` sorts classes into the ordering needed for `wider` chains, using `cmp_modes` to sort mostly by declared priority, byte size, precision, and component properties. `MODE_RANDOM` and `MODE_CC` are handled specially because “wider” is not semantically meaningful there.

Fourth, emission: `main` selects one of several output modes based on CLI flags:

- default: emit full `insn-modes.c` style tables.
- `-h`: emit the generated header declarations.
- `-i`: emit inline helper definitions.
- `-m`: emit a reduced “min” mode table set.

The full emission path calls `emit_insn_modes_c()`, which serializes the mode tables and helper code, including dynamic adjustment logic in `init_adjust_machine_modes()`.

## Dependencies
The file depends on GCC support headers, `mode-classes.def`, and especially `machmode.def`, whose macro expansion is the real source of target-independent mode declarations. Optional compile-time knobs such as `EXTRA_MODES_FILE`, `BITS_PER_UNIT`, `MAX_BITSIZE_MODE_ANY_INT`, `MAX_BITSIZE_MODE_ANY_MODE`, and `NUM_POLY_INT_COEFFS` alter generated data and helper bodies.

Internally it depends on GCC hash-table helpers, allocation utilities, diagnostics, and poly-int types expected by emitted mode-size logic.

## Integration points
`genmodes.cc` is upstream of nearly every backend component that queries `machine_mode` metadata. The generated artifacts provide canonical arrays and helpers for:

- Mode names and classes.
- Size, precision, unit count, inner/component mode, and wider-mode traversal.
- Real format lookup.
- Alignment and mask calculation.
- Dynamic post-startup target adjustments for sizes, alignments, precisions, and formats.
- `__intN` exposure via `int_n_data`.

`init_adjust_machine_modes()` is a key integration point with target-dependent runtime configuration, mutating non-const mode tables when adjustment macros were recorded.

## Risks
This generator has dense implicit invariants. Class-specific validation in `complete_mode()` must stay aligned with `machmode.def` macro usage; otherwise invalid modes may be accepted or valid ones rejected.

Adjustment propagation is subtle. Byte-size and alignment adjustments recursively affect containing complex/vector modes, while other adjustments do not. Incorrect propagation would corrupt generated size/alignment tables in ways that may surface far away in backend code generation.

`calc_wider_mode()` depends on ordering heuristics that combine byte size, precision, component size, and insertion order. Any new mode class semantics could invalidate those assumptions.

The file emits both const and mutable arrays depending on whether adjustments exist. Consumers that accidentally assume unconditional constness or mutability would be brittle.

## Test/build signals
The generator reports diagnostics through GCC’s error machinery and exits fatally if mode construction or validation fails. Successful output varies by CLI mode but should include coherent mode tables and helper functions that compile as generated backend sources.

Important build/runtime signals include:

- No duplicate mode-name diagnostics from `new_mode`.
- Successful completion of `complete_all_modes()` with `have_error == false`.
- Consistent generated `wider`, `size`, `precision`, `nunits`, and alignment tables.
- Valid `init_adjust_machine_modes()` logic when adjustment macros are present.
