# Research: sources/gcc/gcc/memmodel.h

## Purpose
Defines GCC's internal representation of atomic memory-ordering models and provides inline predicates for decoding them.

## Important APIs/data structures
- Bit masks: `MEMMODEL_MASK`, `MEMMODEL_SYNC`, `MEMMODEL_BASE_MASK`.
- `enum memmodel`: `RELAXED`, `CONSUME`, `ACQUIRE`, `RELEASE`, `ACQ_REL`, `SEQ_CST`, plus `SYNC_*` variants and `MEMMODEL_MAX`.
- Inline helpers: `memmodel_from_int`, `memmodel_base`, `is_mm_relaxed`, `is_mm_consume`, `is_mm_acquire`, `is_mm_release`, `is_mm_acq_rel`, `is_mm_seq_cst`, `is_mm_sync`.

## Control flow
- Pure inline classification logic: mask bits off an integer and compare against enum constants.
- The `SYNC` bit is preserved separately so targets can distinguish legacy sync builtins from plain atomic orders.

## Dependencies
- Uses GCC integer types like `HOST_WIDE_INT` and `INTTYPE_MAXIMUM(int)`.
- The comment states ordering must match `libstdc++`'s atomic definitions.

## Integration points
- Shared contract between GCC builtins, target atomics expansion, and libstdc++ atomic semantics.
- Target patterns can inspect the `SYNC` bit to choose stronger or special instruction sequences.

## Risks
- Enum ordering is semantically significant beyond this file.
- The combined bitfield encoding makes it easy for callers to forget to mask target-dependent upper bits before comparing models.

## Test/build signals
- Wide build impact because atomic builtin lowering depends on this header.
- Behavioral validation comes from atomic runtime tests and target-specific code generation checks.
