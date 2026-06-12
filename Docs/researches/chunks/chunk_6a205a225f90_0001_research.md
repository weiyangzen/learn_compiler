# Chunk Research: chunk_6a205a225f90_0001

Source: `sources/llvm-project/mlir/lib/Dialect/Vector/IR/VectorOps.cpp`
Line range: 1-6540

## Scope

This chunk contains the beginning and majority of MLIR Vector dialect operation
implementation code. It starts with file includes, Vector dialect registration,
shared helper routines, then implements verification, parsing/printing, folding,
canonicalization, memory effects, and maskability for many Vector dialect ops.
The chunk ends at line 6540 in the middle of `ScatterFolder::matchAndRewrite`,
so the scatter canonicalization and all later ops are cross-chunk continuations.

## APIs And Operations Covered

- Dialect-level APIs:
  - `VectorDialect::initialize`
  - `VectorDialect::materializeConstant`
  - `VectorInlinerInterface`
  - `buildTerminatedBody`
  - vector subscript attribute/type helpers
- Shared vector transfer helpers:
  - `getTransferMinorIdentityMap`
  - `inferTransferOpMaskType`
  - `verifyTransferOp`
  - `verifyPermutationMap`
  - `printTransferAttrs`
  - transfer in-bounds, full-mask, size-1-permutation-map folds
  - RAW/WAR/WAW transfer value checks
- Shared utility helpers:
  - `getMaskFormat`
  - `isSupportedCombiningKind`
  - `getEffectiveVectorRankForXferOp`
  - `incSlicePosition`
  - `vector::getAsIntegers`
  - `vector::getAsValues`
  - `vector::getConstantVscaleMultiplier`
  - numeric attribute conversion for constant folding
  - integer-array verification helpers for slice attrs
- Operation implementations in this chunk:
  - `MultiDimReductionOp`
  - `ReductionOp`
  - `ContractionOp`
  - `ExtractOp`
  - `FMAOp`
  - `ToElementsOp`
  - `FromElementsOp`
  - `BroadcastOp`
  - `ShuffleOp`
  - `InsertOp`
  - `InsertStridedSliceOp`
  - `OuterProductOp`
  - `ExtractStridedSliceOp`
  - `TransferReadOp`
  - `TransferWriteOp`
  - `LoadOp`
  - `StoreOp`
  - `MaskedLoadOp`
  - `MaskedStoreOp`
  - `GatherOp`
  - `ScatterOp::verify` and the start of `ScatterFolder`

## Dialect Initialization And Shared State

`VectorDialect::initialize` registers generated attributes and operations from
the included `.inc` files, installs the inliner interface, and declares promised
interfaces for memory access, bufferization, subset extraction/insertion, and
LLVM conversion. The dialect materializes normal constants via
`arith::ConstantOp`, but forwards UB poison materialization to the owning UB
dialect.

The file relies heavily on generated declarations from:

- `mlir/Dialect/Vector/IR/VectorDialect.cpp.inc`
- `mlir/Dialect/Vector/IR/VectorEnums.cpp.inc`
- `mlir/Dialect/Vector/IR/VectorAttributes.cpp.inc`
- `mlir/Dialect/Vector/IR/VectorOps.cpp.inc`

State is mostly encoded in operation attributes and operands, not global mutable
state. Important local state conventions include:

- `MaskFormat` classifies masks as all-true, all-false, or unknown by inspecting
  dense i1 constants, `vector.constant_mask`, and partially `vector.create_mask`.
- `kPoisonIndex` on extract/insert/shuffle positions denotes poison semantics.
- Transfer ops use `permutation_map` and `in_bounds` attributes as the central
  state for indexing, masking, and out-of-bounds reasoning.
- Slice ops store offsets/sizes/strides as integer array attributes.
- Canonicalizers often mutate an op in place when the fold is a pure attribute or
  operand simplification.

## Control Flow Summary

Most operation sections follow a common pattern:

1. Builders set default attributes, inferred result types, optional masks, and
   default maps.
2. Parsers/printers preserve custom assembly forms while filling missing default
   attributes.
3. Verifiers enforce type, rank, shape, map, mask, and attribute invariants.
4. Folders handle local simplifications, constants, poison, cast sinking, and
   obvious identity cases.
5. Canonicalization pattern sets register larger use-def rewrites.
6. Memory operations expose effects and cast bubbling where applicable.

The control flow for transfer reads/writes is more involved. Builders and parsers
compute default minor-identity maps and false `in_bounds` arrays. Verification
delegates shared checks to `verifyTransferOp`, then op-specific checks handle
padding, write broadcast dimensions, and permutation map validity. Folding then
tries tensor SSA forwarding, in-bounds inference, all-true mask removal,
size-one map normalization, and memref/tensor cast folding.

## Operation Notes

### Reductions And Contractions

`MultiDimReductionOp` verifies that unreduced dimensions form the destination
type, with scalar result fallback when all dimensions are reduced. It elides
reductions over unit-sized reduced dimensions, preserving masks by shape-casting
or extracting the mask and using `makeArithReduction`.

`ReductionOp` accepts only rank 0 or 1 source vectors and checks that the
combining kind is valid for the element type. It maps `arith::AtomicRMWKind` to
vector reduction operations and elides single-element reductions.

`ContractionOp` has custom build/parse/print logic. Verification checks:

- exactly three indexing maps
- symbol-free projected permutation maps
- map input/output counts against iterator count and operand rank
- at least one contracting dimension
- well-formed contracting and batch dimension maps
- accumulator/result shape inferred from LHS/RHS maps
- supported combining kind
- delayed `IndexingMapOpInterface::verifyImpl`

Canonicalization folds `arith.addi/addf(vector.contract(... zero acc), x)` into
a cloned `vector.contract` using `x` as accumulator.

### Extract, Insert, Shuffle, Broadcast, Elements

`ExtractOp` supports static and dynamic positions. It rejects 0-D vector result
types, validates dynamic/static marker consistency, accepts poison indices, and
has many folds:

- empty-position identity
- poison source or poison index
- dense constant extraction
- extract-of-extract position concatenation
- extract through insert/transpose chains
- extract from broadcast, shuffle, shape_cast, extract_strided_slice,
  insert_strided_slice chains, and from_elements

Canonicalizers rewrite extract from broadcast/masks, extract to shape_cast,
shape_cast-related extraction, from_elements subvector extraction, and
insert-unit-dim cases.

`ToElementsOp` folds `to_elements(from_elements)`, moves through shape_cast, and
folds scalar broadcasts. Its canonicalizer expands vector-source broadcasts by
creating `to_elements` of the source and remapping each destination element via
broadcast index rules.

`FromElementsOp` folds exact `from_elements(to_elements(x))`, folds all-constant
operands into a dense attribute, rewrites identical elements as a broadcast, and
recognizes contiguous scalar extracts as an extract plus shape_cast.

`BroadcastOp` verifies scalar or vector broadcasting, including scalable-dim
compatibility. It folds identity, broadcast of compatible shape_cast, scalar and
splat constants, and poison. Canonicalizers remove nested broadcasts and rewrite
same-element-count broadcasts to shape_cast. `createOrFoldBroadcastOp` supports
non-leading broadcast dimensions by building a legal leading broadcast then
optionally transposing.

`ShuffleOp` verifies rank compatibility, trailing dimension compatibility, mask
length, and mask index range including poison. It folds identity masks, poison
operands, all-poison inputs, and constant 1-D input masks. Canonicalizers handle
0-D shuffles as broadcast, splat shuffles as broadcast, interleave masks as
`vector.interleave`, and unused operands/results as UB poison.

`InsertOp` validates source/destination rank relationships and static/dynamic
positions. It folds empty-position full-vector insert, constant dynamic indices,
repeated inserts at the same position, poison indices, and dense destination
constant insertion. Canonicalizers rewrite same-element-count vector insert to
broadcast, splat insert to broadcast, and fully initialized insert chains to
`vector.from_elements`.

### Strided Slices And Outer Product

`InsertStridedSliceOp` verifies offset/stride ranks, source rank <= destination
rank, offset/shape bounds, currently unit strides only, and scalable-dim
compatibility. Folds same-type insert to the source. Canonicalizers remove
splat-like no-op insertion, insert(extract(dst), dst), and constant insertion
into dense vector constants.

`ExtractStridedSliceOp` infers result shape from prefix sizes plus remaining
source dims, verifies array ranks/ranges, checks scalable sizes, folds identity,
folds through insert_strided_slice chains, and folds splat/non-splat dense
constants. Canonicalizers combine nested slices, rewrite slices of masks,
distribute slices through broadcasts, rewrite splat-like slices as broadcasts,
and rewrite contiguous slices to extract plus shape_cast.

`OuterProductOp` has custom parse/print. It supports vector-vector outer product
and vector-scalar AXPY style operation, verifies rank/result shape, scalable dim
restrictions, accumulator/result match, and supported combining kind. It provides
the expected mask type as result-shaped i1 vector.

### Transfer, Load/Store, Masked Memory, Gather/Scatter

`TransferReadOp` builders default padding to `ub.poison` and default maps to
minor identity. Parser resolves optional mask using `inferTransferOpMaskType`.
Verification enforces shaped source, index count, source/vector/padding element
compatibility, no masks for vector element types, mask type equality, in-bounds
rank, and projected permutation semantics. Folds include tensor RAW forwarding,
in-bounds inference, all-true mask removal, size-1 map normalization,
memref/tensor cast folding. It reports memory read effects only for memrefs,
is speculatable for tensor semantics, and can bubble down memory-space casts.
The canonicalizer can rewrite read-after-write with different permutation maps
into broadcast plus transpose when tensor semantics and chunk equality prove it.

`TransferWriteOp` builders infer tensor result type for ranked tensors and
default maps/in-bounds. Parser resolves optional mask similarly to read.
Verification rejects broadcast dims, checks shaped destination, index count,
mask type, and projected permutation semantics. Folds include full-tensor
read-init-write identity, write-after-read identity, in-bounds inference,
all-true mask removal, size-1 map normalization, and memref cast folding. It
reports memory write effects for memrefs, is speculatable for tensor semantics,
and can bubble down memory-space casts. Canonicalizers implement WAW chain
cleanup and a tensor slice/transfer_write swap that improves in-place
bufferization when a full slice is overwritten.

`LoadOp` and `StoreOp` verify memref layout, rank, index count, vector memref
element compatibility, and scalar element compatibility. They fold memref casts,
report unroll shapes, and support memory-space cast bubbling. The layout helper
allows scalar-equivalent vectors without last-dim unit stride but otherwise
requires the most minor memref dimension to have unit stride.

`MaskedLoadOp` and `MaskedStoreOp` verify element types, index count, and mask
shape equality. Canonicalizers use `getMaskFormat`: all-true masked load/store
becomes unmasked load/store, all-false load returns pass-through, and all-false
store erases the op. Both fold memref casts and bubble memory-space casts.

`GatherOp` verifies memref/tensor base, element types, offset count, index/mask
shape equality, pass-through type, and memref-only alignment. It exposes the
expected mask type and unroll shape. Canonicalizers replace all-false gather
with pass-through and rewrite fixed 1-D zero-based contiguous gathers to
`vector.maskedload`.

`ScatterOp::verify` is fully present: it checks memref/tensor base, element
types, offset count, index/mask/value shape equality, and memref-only alignment.
The chunk ends inside `ScatterFolder::matchAndRewrite`, so scatter folding and
canonicalizer registration are unresolved in this chunk.

## Dependencies

Key MLIR dependencies visible in this chunk:

- Affine maps and expressions for contraction and transfer permutation logic.
- Arith ops/constants and fast-math attributes for reductions and canonicalized
  arithmetic.
- MemRef and Tensor dialect helpers for cast folding and slice transfer swaps.
- UB dialect poison matching/materialization for poison constants and poison
  index semantics.
- Bufferization, subset, memory-access, value-bounds, and conversion interfaces
  declared on vector ops.
- `DataLayout::closest` for bitwidth checks in transfer verification.
- `ValueBoundsConstraintSet` and affine constant-delta computation for transfer
  disjointness with dynamic indices.
- Indexing utilities such as `linearize`, `delinearize`, `computeStrides`,
  `applyPermutationMap`, and `invertPermutationVector`.

## Risks And Edge Cases

- Many folds intentionally skip dynamic positions, scalable vectors, 0-D vector
  cases, non-unit strides, masks, or vector element source types. These are
  correctness-preserving limitations but are easy future extension points.
- Several folders mutate operations in place. Incorrect operand reconstruction
  for dynamic/static position folding could desynchronize `static_position` and
  `dynamic_position`; `ExtractOp::verify` explicitly guards this.
- Dense constant folding is capped or restricted in some places to avoid IR size
  explosions, but extract/from_elements folds can still materialize many
  constants when applied repeatedly.
- Poison handling is partial. Some folds return whole-op poison for poison
  indices, while shuffle constant folding uses a non-poison element placeholder
  for poison mask lanes because partial poison vectors are not supported.
- Transfer disjointness is conservative for dynamic indices unless bounds
  analysis is enabled. Incorrect disjointness would create unsafe RAW/WAW folds.
- Transfer verification for vector element types uses minor 1-D bitwidth
  divisibility. This depends on `DataLayout` and vector shape assumptions.
- `foldTransferInBoundsAttribute` has TODOs for 0-D transfers and conservative
  bounds inference.
- `TransferReadAfterWriteToBroadcast` assumes equal transfer chunks and bails on
  unused dims in the composed map; extensions here need careful permutation and
  broadcast reasoning.
- `SwapExtractSliceOfTransferWrite` requires full overwrite, matching slice
  sizes, zero offsets in the original transfer/extract, static vector shape, and
  unit strides. Relaxing these conditions risks changing tensor SSA semantics.
- The source has small spelling/comment issues visible in this chunk
  (`IteratyType`, `Cheeck`, `patialoverlap`, `TranferWriteOp`), but they are not
  behavioral.

## Unresolved Cross-Chunk References

- The chunk stops at line 6540 inside `ScatterFolder::matchAndRewrite`; the
  behavior for all-false scatter masks, contiguous scatter rewriting, scatter
  canonicalizer registration, and scatter cast bubbling continues after this
  chunk.
- Later sections listed by the section scan but outside this chunk include
  `ExpandLoadOp`, `CompressStoreOp`, `ShapeCastOp`, `BitCastOp`, `TypeCastOp`,
  `TransposeOp`, `ConstantMaskOp`, `CreateMaskOp`, `MaskOp`, `ScanOp`,
  `StepOp`, `InterleaveOp`, and `DeinterleaveOp`.
- Several helpers referenced here are declared/generated outside this chunk,
  including operation classes, attr names, interface methods, generated enum
  attributes, and methods like `hasOutOfBoundsDim`, `getTransferRank`,
  `getTransferChunkAccessed`, `hasPureTensorSemantics`,
  `hasPureBufferSemantics`, `getInBoundsValues`, and maskable op plumbing.
- `makeArithReduction`, `populateVectorToVectorCanonicalizationPatterns`,
  mask-region helpers, and remaining mask/step/interleave implementations are
  referenced or conceptually connected but live after this chunk.
