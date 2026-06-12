# Chunk Research: chunk_89f462d78c4a_0002

Source path: `sources/llvm-project/mlir/lib/Dialect/Linalg/IR/LinalgOps.cpp`
Line range: 6559-6795

## Scope

This chunk closes the `FoldTensorCastUnPackOp` rewrite for `tensor.unpack`, implements the C++ hooks for `linalg.batch_reduce_matmul`, and starts the `LinalgDialect` section with canonicalization pattern registration plus constant materialization.

## APIs And Entry Points

- `FoldTensorCastUnPackOp::matchAndRewrite` tail: clones an `UnPackOp` with a more static source operand and updated mixed tile sizes, preserves discardable attributes, and replaces the old op with the new result or a `tensor::CastOp` back to the original result type when needed.
- `BatchReduceMatmulOp::getIteratorTypesArray`: returns four loop iterator types: reduction over batch, parallel M, parallel N, and reduction K.
- `BatchReduceMatmulOp::getDefaultIndexingMaps`: builds default affine maps over `(batch, m, n, k)`:
  - lhs: `(d0, d1, d3)`
  - rhs: `(d0, d3, d2)`
  - output: `(d1, d2)`
- `BatchReduceMatmulOp::isDefaultIndexingMaps`: validates an attribute as exactly three affine maps whose result positions match the defaults above.
- `BatchReduceMatmulOp::getNumRegionArgs`: declares three region arguments, corresponding to lhs scalar, rhs scalar, and accumulator/output scalar.
- `BatchReduceMatmulOp::getLibraryCallName`: delegates to the generic linalg library-call name generator.
- `BatchReduceMatmulOp::hasUserDefinedMaps`: compares explicit indexing maps against defaults to detect broadcast/transpose semantics.
- `BatchReduceMatmulOp::isValidLhsRhsBroadcastMap`: op-specific broadcast validation hook used by shared batch-matmul verification helpers.
- `BatchReduceMatmulOp::regionBuilder`: builds the scalar computation body for the named op.
- `BatchReduceMatmulOp::parse` and `BatchReduceMatmulOp::print`: implement the custom assembly format, including optional explicit `indexing_maps`.
- `BatchReduceMatmulOp::verify`: performs extra verification only when maps differ from defaults.
- `BatchReduceMatmulOp::fold`: forwards to `memref::foldMemRefCast`.
- `BatchReduceMatmulOp::getEffects` and `getSpeculatability`: implement side-effect and speculation hooks through generic linalg helpers.
- `LinalgDialect::getCanonicalizationPatterns`: registers dialect-level canonicalization patterns: `EraseDeadLinalgOp`, `FoldTensorCastConsumerOp`, `FoldTensorCastPackOp`, `FoldTensorCastUnPackOp`, and `InferStaticShapeOfOperands`.
- `LinalgDialect::materializeConstant`: materializes dialect constants as `arith::ConstantOp`.

## Control Flow

The `UnPackOp` cast-folding rewrite reaches this chunk after earlier code has found a foldable `tensor.cast`, computed replacement operand/result types, and recomputed mixed tile sizes. It creates a replacement `UnPackOp`, copies discardable attributes, conditionally inserts a result cast to keep the original result type, replaces the old op, and returns success.

`BatchReduceMatmulOp` default construction is data driven: iterator types and indexing maps define a 4-D iteration space with two reductions. The parser first accepts an optional `indexing_maps = [...]` clause. If omitted, it synthesizes default maps. It then stores the maps as an operation attribute and delegates the rest of named structured op parsing, including operands, results, and region parsing, to `parseNamedStructuredOp`.

The printer computes the default map attributes and emits `indexing_maps` only when the operation maps differ from those defaults. It then calls `printNamedStructuredOp` while eliding segment-size, memoized-indexing-map, and user-facing indexing-map attributes from the generic attribute list.

Verification is intentionally split. A pure default `batch_reduce_matmul` is left to the structured op interface verifier. When maps are user-defined, the verifier iterates all three operand positions and calls the shared `verifyExtendedBatchVariantMatmulSemantic` helper. That helper, defined earlier in the file, dispatches to input-map or output-map checks depending on operand index.

The region builder enforces exactly three block arguments, casts both multiplicands to the accumulator/output type with signed casts, multiplies them, adds the product to the accumulator, and yields the new accumulator value. It returns early if diagnostic-aware helper calls fail.

Side-effect and speculation control flow is shallow: tensor-only forms report no memory effects; non-tensor forms delegate to the generic linalg effect collector. Speculatability is delegated unconditionally to the generic implementation.

## State And Data Model

- `BatchReduceMatmulOp` stores `indexing_maps` as an `ArrayAttr` of three `AffineMapAttr` entries. Defaults are always based on four dimensions ordered as batch, M, N, K.
- Region state is represented by three block arguments. The third argument's type is the target type for signed casts of the lhs and rhs scalar values.
- The op can carry a `cast` attribute at the TableGen level, but this chunk's region builder hardcodes `TypeFn::cast_signed`, matching the default contract visible in the op declaration.
- The fold and memory-effect hooks depend on the operation's operand/result storage mode. Tensor semantics allow no memory effects, while memref semantics are delegated to generic linalg behavior and may fold memref casts.
- The dialect canonicalization pattern set includes rewrite classes defined earlier in this same source file. This chunk wires `FoldTensorCastUnPackOp` into the dialect-level pattern population.

## Dependencies

Internal helpers and APIs referenced from outside this line range:

- `getNewMixedTileSizes`, `tensor::hasFoldableTensorCastOperand`, and `tensor::getUpdatedOperandsAfterCastOpFolding` feed the `UnPackOp` rewrite path immediately before this chunk.
- `UnPackOp::create`, `tensor::CastOp::create`, `PatternRewriter`, and discardable attribute APIs are MLIR operation construction/rewrite dependencies.
- `bindDims`, `AffineMap::get`, `AffineMapAttr`, `ArrayAttr`, `AffineDimExpr`, and affine-expression predicates implement map construction and validation.
- `getAffineResultPositions` is an earlier local helper that rejects non-affine-map attributes or non-dim affine results when checking default maps.
- `parseNamedStructuredOp` and `printNamedStructuredOp` are earlier local helpers for named structured op assembly.
- `RegionBuilderHelper`, `TypeFn`, and `BinaryFn` provide scalar region body generation.
- `verifyExtendedBatchVariantMatmulSemantic`, `verifyInputMaps`, and `verifyOutputMap` are earlier template helpers shared with `BatchMatmulOp`.
- `memref::foldMemRefCast`, `hasPureTensorSemantics`, `getGenericEffectsImpl`, and `getGenericSpeculatabilityImpl` provide generic fold/effect/speculation behavior.
- `generateLibraryCallName` provides linalg library symbol naming.
- `EraseDeadLinalgOp`, `FoldTensorCastConsumerOp`, `FoldTensorCastPackOp`, `FoldTensorCastUnPackOp`, and `InferStaticShapeOfOperands` are rewrite patterns registered by the dialect.
- `arith::ConstantOp::materialize` is the dialect's constant materialization backend.

## Risks And Edge Cases

- `FoldTensorCastUnPackOp` preserves discardable attributes even though the comment says strict semantics would discard them. This is intentional but fragile because downstream behavior may depend on attributes classified as discardable.
- The replacement `UnPackOp` may produce a more static result type than the original op. The inserted `tensor.cast` protects SSA type compatibility, but it also leaves cleanup to later canonicalization.
- `isDefaultIndexingMaps` only accepts affine dim expressions in the expected positions. Semantically equivalent maps with symbols, composed expressions, or altered but equivalent expression forms are not considered default.
- `hasUserDefinedMaps` uses direct `AffineMap` vector comparison. Any syntactically different but semantically equivalent map set triggers extended verification and custom printing.
- `isValidLhsRhsBroadcastMap` asserts fewer than three result dimensions. The shared verifier enforces `<= 3` before calling it for broadcasts, so a three-result broadcast map would satisfy the earlier bound but violate this assertion if it were ever classified as broadcast. The exact safety depends on `isBroadcasted` behavior outside this chunk.
- Broadcast validation has a TODO: requiring K to appear in each broadcast input map may be stricter than mathematically necessary.
- The region builder checks both cast results only after using them to request multiplication. If cast construction fails by returning null, the helper must tolerate null inputs to avoid diagnostics or crashes.
- The TableGen op has a `cast` attribute, but this chunk's region builder always uses signed casts. If non-default cast modes are intended, behavior depends on code outside this chunk.
- `fold` only invokes memref cast folding; tensor constant/shape folding for this op is not implemented here.
- `getEffects` returns no effects for pure tensor semantics and delegates memref behavior. Incorrect `hasPureTensorSemantics` classification would affect memory-effect modeling.

## Unresolved Cross-Chunk References

- The start of `FoldTensorCastUnPackOp::matchAndRewrite`, including how `newMixedTileSizes` is computed, is in the immediately preceding chunk.
- The op declaration in `LinalgStructuredOps.td` defines the public operands, attributes, builders, custom assembly, folder, verifier, and contraction interface; this chunk implements the C++ side only.
- `buildBatchReduceMatmulOp` is defined near the top of the file and initializes default maps for builders before delegating to `buildStructuredOp`.
- The shared batch matmul semantic verifier is earlier in this file and determines the full legality of transpose and broadcast maps.
- `parseNamedStructuredOp`, `printNamedStructuredOp`, generic effects/speculation helpers, and canonicalization pattern class bodies are all defined outside this chunk.
- Any dialect registration code that exposes `LinalgDialect::getCanonicalizationPatterns` and `materializeConstant` to MLIR infrastructure is outside this line range.
