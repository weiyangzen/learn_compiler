# Chunk Research: chunk_014f7a37a6d9_0001

Source: `sources/llvm-project/mlir/lib/Dialect/Linalg/IR/LinalgOps.cpp`
Line range: 1-6558

## Scope

This chunk covers almost all of `LinalgOps.cpp`: shared helpers, named structured-op parsing/printing/region builders, canonicalization and folding for core Linalg ops, tiling/reification for Softmax and Winograd transforms, extended matmul semantics, elementwise semantics, and most of Pack/UnPack. The chunk ends inside `FoldTensorCastUnPackOp::matchAndRewrite`, so the final rewrite body and the file-level dialect hooks are outside this chunk.

## APIs And Entry Points

- General shape/slice helpers:
  - `getDimValue`, `linalg::createOrFoldDimOp`, and `linalg::createFoldedDimOp` select static index attrs or `tensor.dim`/`memref.dim`.
  - `getSlice` dispatches to `tensor.extract_slice` or `memref.subview`.
  - `getScalarConstantAttrFromDenseSplat` recognizes dense splat constants for broadcast/transpose folding.
- Structured op construction and assembly:
  - `fillStructuredOpRegion`, `buildStructuredOp`, `buildMatmulOp`, `buildBatchMatmulOp`, and `buildBatchReduceMatmulOp` populate operands, result tensor types, `operandSegmentSizes`, `indexing_maps`, and generated regions.
  - `parseCommonStructuredOpParts`, `printCommonStructuredOpParts`, `parseNamedStructuredOp`, and `printNamedStructuredOp` define common custom syntax for `ins`, `outs`, optional properties/attributes, region construction, and result types.
  - `parseDstStyleOp` is the shared parser for destination-style ops such as `map`, `reduce`, `transpose`, and `broadcast`.
- Generated-region support:
  - `RegionBuilderHelper` exposes unary, binary, ternary, cast, constant, index, and yield builders used by generated named structured ops and manually implemented named ops.
  - It maps Linalg DSL functions to `arith`, `math`, and `complex` ops and handles signed/unsigned scalar conversion through `convertScalarToDtype`.
- Op families implemented in this chunk:
  - `CopyOp`, `FillOp`, `GenericOp`, `MapOp`, `ReduceOp`, `TransposeOp`, `BroadcastOp`, `YieldOp`, `IndexOp`.
  - Named/generated include points for `LinalgNamedStructuredOps.yamlgen.cpp.inc`, `LinalgOps.cpp.inc`, `LinalgStructuredOps.cpp.inc`, and `LinalgRelayoutOps.cpp.inc`.
  - Utility APIs `extractOrIdentityMap`, `makeAffineDimExprs`, `concat`, `generateLibraryCallName`.
  - Interface rewrite patterns `EraseDeadLinalgOp`, `FoldTensorCastConsumerOp`, `InferStaticShapeOfOperands`.
  - `SoftmaxOp`, `WinogradFilterTransformOp`, `WinogradInputTransformOp`, `WinogradOutputTransformOp`.
  - `MatmulOp`, transpose variants, batch transpose variants, `ContractOp`, `BatchMatmulOp`, `ElementwiseOp`.
  - Pack/UnPack common APIs plus `PackOp` and most of `UnPackOp`.

## Control Flow

- Builders derive result tensor types from destination operands when explicit result types are omitted, then create a region with scalar block arguments matching input and output element types.
- Parsers first collect operands/types/attributes, resolve operands, set segment-size attributes or properties, then either synthesize a generated region or parse an explicit region.
- Printers usually elide structural attributes (`operandSegmentSizes`, memoized maps, default maps, dimensions/permutation attributes) and print compact short forms when possible.
- `RegionBuilderHelper` is a dispatch layer:
  - Unary functions require floating-point values and build `math` or floating `arith` ops.
  - Binary functions choose complex, float, integer, or bool-specific ops. Unsupported bool division/subtraction and invalid unsigned ops either diagnose or assert depending on `emitError`.
  - Type functions lower to scalar conversion.
- Canonicalizers and folders are pattern-driven:
  - `CopyOp` removes self copies.
  - `FillOp` folds through reshape, pad, insert-slice/pad, extract, pack, copy, transpose, and concat.
  - `GenericOp`/`BroadcastOp` use identity erasure patterns.
  - `TransposeOp` folds identity/single-dim permutations, transpose chains, splat constants, and transpose-after-broadcast into broadcast-after-transpose.
  - Linalg-wide patterns erase dead memref zero-extent ops, fold tensor casts through producers/consumers, and infer static operand/result shapes from indexing maps.
- Tiling flow:
  - `SoftmaxOp` creates slices for input/output, clones the op for the tile, and maps result tile positions one-to-one.
  - Winograd transform ops compute iteration domains from relevant input/output dimensions, map result tile offsets/sizes through fixed Winograd alpha/tile formulas, then clone tiled ops over extracted slices.
- Decomposition flow:
  - `SoftmaxOp::decomposeOperation` emits max reduction, subtract+exp, sum reduction, and division using helper-created `linalg.generic` ops.
- Matmul/control semantics:
  - Default maps are created from bound affine dims.
  - Custom map verification checks result-expression subsets, broadcast shape intent, batch/output dim validity, and transpose-like default-map variants.
  - Region builders cast lhs/rhs to accumulator type, multiply, add to accumulator, and yield.
- Pack/UnPack flow:
  - Parsers collect source, optional padding for pack, optional outer permutation, inner dim positions, mixed static/dynamic tiles, destination, types, segment sizes, and tensor result type when not memref.
  - Common verification checks ranked source/dest, pure tensor or pure buffer semantics, result count, nonzero tiles, valid unique/in-range positions, rank relation, inner tile consistency, and compatible inferred packed shape.
  - Pack verification additionally checks padding value type and requires padding when static divisibility cannot prove full tiles.
  - Canonicalizers fold inverse pack/unpack pairs, drop unnecessary padding, push static casts into source/destination/result types, fold constants by reshaping dense attributes, and fold tensor casts into consumers.
  - UnPack also folds destination-style result destinations back to original init operands and can absorb compatible `tensor.extract_slice` into its destination.

## State And Data Model

- The primary persistent IR state managed here is encoded in operands, result types, regions, and attributes:
  - `operandSegmentSizes` partitions destination-style input/output/padding/tile operands.
  - `indexing_maps`, `iterator_types`, `dimensions`, `permutation`, `kind`, `cast`, `inner_dims_pos`, `outer_dims_perm`, and `static_inner_tiles` drive verification and region construction.
  - Tensor results are present for pure tensor destination-style ops; pure buffer variants produce no results.
- Shape state is represented as `ShapedType` static dimensions, `OpFoldResult` mixed values/attrs, and dynamic `tensor.dim`/`memref.dim` operations.
- Memory-effect state distinguishes tensor value semantics from memref buffer semantics:
  - Pure tensor ops are generally recursively speculatable and have no memory effects.
  - Buffer destination-style ops read inputs, may read inits if payload uses init values, and write output buffers.
  - Pack/UnPack memref variants read source and read/write dest.
- Pack/UnPack maintain a compact tiling state:
  - `inner_dims_pos` identifies original dimensions being tiled.
  - mixed tile sizes are split across `inner_tiles` dynamic operands and `static_inner_tiles`.
  - `outer_dims_perm` optionally permutes the outer packed dimensions.
  - packed shape equals outer shape plus inner tile dimensions; unpacked shape is recovered by multiplying tiled outer dims by tiles and applying inverse outer permutation.

## Dependencies

- MLIR dialect dependencies: Affine, Arith, Complex, Math, MemRef, SparseTensor, Tensor, and Linalg tablegen/generated includes.
- MLIR utility/interface dependencies: indexing utilities, reshape/static-value/verification utilities, affine maps/attributes/builders/matchers/op implementation/patterns/type utilities, `InferTypeOpInterface`, and side-effect interfaces.
- LLVM dependencies: dense maps/sets, STL helpers, set operations, small vectors, string sets, type switch, formatting, interleaving, logical result, math extras, and raw streams.
- Important external helper APIs used but not defined in this chunk include `convertScalarToDtype`, `reshapeConstantSource`, `verifyStructuredOpInterface` behavior from interfaces/generated code, `clone`, `tensor::canFoldIntoProducerOp`, `tensor::hasFoldableTensorCastOperand`, `tensor::getUpdatedOperandsAfterCastOpFolding`, `reifyResultShapes`, `verifyCompatibleShape`, `verifyRanksMatch`, `isEqualConstantIntOrValue`, and affine composition helpers.

## Risks And Edge Cases

- Region construction often asserts on unsupported type combinations when no parser diagnostic callback is available; malformed generated calls can crash rather than produce recoverable diagnostics.
- Several helpers assume ranked shaped types after earlier verification. Calling them before verifier guarantees can trigger casts/asserts.
- `parseCommonStructuredOpParts` has backward-compatibility logic for inherent properties versus discardable attributes; mistakes here affect all named structured op assembly.
- `EraseIdentityLinalgOp` requires equal maps and simple yield-only bodies; mixed tensor/buffer semantics are intentionally unsupported.
- Tensor cast folding is block-local to avoid invalid motion across conditional regions, but cloned ops preserve discardable attrs in places where comments note the abstraction is imperfect.
- `SoftmaxOp::reifyResultShapes` uses input static dims for output static dims; this relies on verifier shape compatibility.
- Winograd tiling formulas use fixed dimension index accessors and static alpha assumptions; dynamic spatial shapes are handled selectively, but incorrect output rank/layout would cascade into bad slices.
- Extended matmul map verification only validates a constrained broadcast/transpose interpretation; comments note possible relaxation around K-dimension broadcast inference.
- Pack/UnPack dynamic tiles and dynamic dimensions are conservative:
  - zero static tiles are rejected, but non-constant dynamic tile validity is mostly deferred.
  - pack without padding is rejected only when static reasoning proves partial tiles; dynamic cases can be undefined behavior per verifier comment.
  - `requirePaddingValueStrict` is stricter than normal verifier and treats dynamic evidence as requiring padding.
  - static shape inference avoids tiled dims and only propagates sizes across non-tiled dimensions.
- Memref pack/unpack canonicalizations and folds are explicitly not supported in several paths.
- `UnPackOp::canFoldSliceOp` only allows non-rank-reducing, zero-offset, unit-stride slices and requires enough static evidence to prove the slice trims less than one tile on tiled dims and does not affect untiled dims.

## Unresolved Cross-Chunk References

- The chunk ends at line 6558 in the middle of `FoldTensorCastUnPackOp::matchAndRewrite`; the remainder of that rewrite, its pattern registration, and any following `BatchReduceMatmulOp`/dialect-level hooks are outside this chunk.
- `BatchReduceMatmulOp` is referenced by `buildBatchReduceMatmulOp`, `verifyInputMaps`, `verifyOutputMap`, and `verifyExtendedBatchVariantMatmulSemantic`, but its concrete implementation starts after this chunk.
- Final `LinalgDialect::getCanonicalizationPatterns` and `LinalgDialect::materializeConstant` implementations are outside this chunk, so pattern registration for some local patterns must be confirmed in the next chunk.
- Generated `.inc` files provide many op classes, accessors, generated canonicalizers/folders, and structured interface verification used by this chunk but are not expanded here.
- Tablegen/YAML definitions determine attributes such as `UnaryFn`, `BinaryFn`, `TernaryFn`, `TypeFn`, `ElementwiseKind`, dimension accessors, and op traits; this chunk only shows their C++ use.
