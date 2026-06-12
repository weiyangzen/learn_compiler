# Chunk Research: chunk_fb3a0d862e23_0002

Source: `sources/llvm-project/mlir/lib/Dialect/Vector/IR/VectorOps.cpp`
Line range: 6541-8426

## Scope

This chunk covers the tail of `ScatterOp` canonicalization and then implements verification, folding, canonicalization, builders, parsing/printing, unroll shape hooks, range inference, and helper utilities for many late `vector` dialect ops: expand/compress memory ops, shape/bit/type casts, transpose, masks, scan, reductions, step, masking utilities, interleave/deinterleave, and final TableGen include points.

## APIs and Entry Points

- `ScatterOp::getCanonicalizationPatterns` registers `ScatterFolder` and `FoldContiguousScatter`; `ScatterOp::bubbleDownCasts` delegates base operand memory-space cast bubbling to `mlir::detail::bubbleDownInPlaceMemorySpaceCastImpl`.
- `ExpandLoadOp::verify`, `getCanonicalizationPatterns`, and `bubbleDownCasts` validate element/index/mask/pass-through types, fold all-true masks to `vector.load`, fold all-false masks to `pass_thru`, and bubble base casts through the result.
- `CompressStoreOp::verify`, `getCanonicalizationPatterns`, and `bubbleDownCasts` validate element/index/mask types, fold all-true masks to `vector.store`, fold all-false masks by erasing the op, and bubble base casts without results.
- `ShapeCastOp` supplies range propagation, unroll shape, verifier, folder, and canonicalization patterns for casts through masks, broadcasts, and `from_elements`.
- `BitCastOp` verifies rank/dimension and bitwidth compatibility under `DataLayout`, folds no-op and chained bitcasts, and handles limited splat constant widening cases.
- `TypeCastOp` builds and verifies the canonical memref-of-vector reinterpretation shape, preserving scalar element type, concatenated shape, identity layout, and memory space.
- `TransposeOp` builds result types from permutations, folds splats/poison/order-preserving identities, verifies permutations, exposes unroll/range hooks, and registers several transpose-specific canonicalizers.
- `ConstantMaskOp` provides all-true/all-false builder support, verifier, `isAllOnesMask`, and folds constant masks to boolean splats when possible.
- `CreateMaskOp` provides a mixed `OpFoldResult` builder, verifier, and canonicalizer that converts static or vscale-derived masks into `ConstantMaskOp`.
- `MaskOp` implements builders, parser, printer, terminator insertion, verifier, fold, canonicalizer, and `MaskingOpInterface` accessors.
- `ScanOp::verify` checks scan dimension, initial value rank/shape, and reduction kind/type compatibility.
- `populateVectorToVectorCanonicalizationPatterns` registers a cross-op subset of vector-to-vector canonicalization patterns.
- `makeArithReduction` lowers `CombiningKind` to the corresponding `arith` op and applies `selectPassthru`.
- `StepOp` supplies range inference and a comparison canonicalizer for provably uniform comparisons against constants.
- `createMaskOpRegion`, `maskOperation`, and `selectPassthru` are helper APIs for wrapping maskable operations and threading pass-through values.
- `InterleaveOp` and `DeinterleaveOp` expose unroll shapes; `InterleaveOp` also folds an interleave/deinterleave round trip.
- The chunk ends by including generated vector attribute and op method definitions via `VectorAttributes.cpp.inc` and `VectorOps.cpp.inc`.

## Control Flow

- Scatter handling begins mid-pattern. The visible `ScatterFolder` branch checks the base shaped type, classifies memref versus ranked tensor, and only folds all-false masks: memref scatters are erased because they have no result, while tensor scatters are replaced by the original base tensor. All-true and unknown masks fail. `FoldContiguousScatter` then rewrites memref-only scatters with zero-based contiguous indices to `MaskedStoreOp`.
- Expand/compress canonicalization is mask-format driven. All-true masks drop the mask abstraction by emitting ordinary load/store operations; all-false masks replace a load-like op with pass-through data or erase a store-like op.
- Shape cast folding first handles no-ops, then collapses nested `shape_cast`, then bypasses order-preserving transposes by mutating the operand to the transpose input, then returns the original broadcast source when source/result types match, then reshapes dense constants or propagates poison.
- Shape-cast canonicalization contains three rewrite patterns: dropping trailing non-scalable unit dimensions from `create_mask` or `constant_mask`; replacing `shape_cast(broadcast(x))` with a direct broadcast if broadcastability and stretching semantics are preserved; and recreating `from_elements` with the shape-cast result type.
- Bitcast folding is deliberately narrow. It collapses no-op and nested bitcasts, then only rewrites splat dense constants for selected widening cases: `f16` splat patterns into `f32`, and integer splat values into wider integer element types by duplicating the lower-width pattern.
- Transpose folding and canonicalization are layered. The fold handles splat constants, poison, and identity/order-preserving cases. Rewrite patterns compose adjacent transposes, convert splat-like transposes to broadcasts, transpose mask operands or constant mask dimensions, absorb order-preserving transpose through shape casts, permute `from_elements` operands using inverse permutation plus linearization helpers, and fold transpose of broadcast only when the permutation stays local to broadcast-equivalent groups.
- Mask operations parse as a mask operand, optional pass-through operand, a single region, optional attributes, and mask/result types. `ensureTerminator` inserts `vector.yield` for empty bodies or single non-terminated maskable operations. Verification then enforces one masked op plus terminator, `MaskableOpInterface`, result/yield consistency, at most one vector result, expected mask type, and pass-through support/type consistency.
- `MaskOp::fold` first removes empty masks without pass-through by forwarding yielded values. If the mask is all true and there is a maskable op, it moves the masked op before the `vector.mask`, drops its uses, and forwards the moved op results. Empty masks with pass-through require the canonicalizer because they create `arith.select`.
- `CreateMaskFolder` walks operands dimension-by-dimension, accepting constant integers or constant vscale multipliers where legal, clamps dimensions into bounds, normalizes any zero dimension to an all-zero mask, and replaces the dynamic mask with `ConstantMaskOp`.
- `StepCompareFolder` walks all uses of a `vector.step`, finds `arith.cmpi` users where step is operand 0 and operand 1 is a constant, proves certain unsigned/equality predicates are uniform over the finite step range, creates a boolean dense constant after the compare, and replaces the compare.

## State and Data Model

- Most state is encoded in operation operands, results, types, attributes, and regions; this chunk does not introduce persistent global state.
- Rewriters mutate IR by replacing, erasing, or moving operations. Notable in-place changes include `ShapeCastOp::fold` calling `setOperand` for nested shape-casts and order-preserving transposes, and `MaskOp::fold` moving the masked operation out of its region.
- Shape and mask reasoning is primarily based on `VectorType` rank, static shape, scalable dimension flags, element types, and mask dimension sizes.
- `TypeCastOp` uses a derived "concatenated shape" model from memref dimensions plus nested vector element dimensions.
- `BitCastOp` depends on `DataLayout::closest(*this)` to compute source/result element bit widths, so verification can be data-layout sensitive.
- Region state for `MaskOp` is constrained to a single block with either only `vector.yield` or one maskable operation followed by `vector.yield`.

## Dependencies

- Internal helpers and APIs visible by use include `verifyElementTypesMatch`, `getMaskFormat`, `isZeroBasedContiguousSeq`, `isBroadcastableTo`, `getScalarSplatSource`, `computeStrides`, `delinearize`, `linearize`, `getConstantIntValue`, `getConstantVscaleMultiplier`, `isSupportedCombiningKind`, `stringifyCombiningKind`, and `mlir::detail::bubbleDownInPlaceMemorySpaceCastImpl`.
- The chunk depends on MLIR IR infrastructure: `OpBuilder`, `OperationState`, `PatternRewriter`, `RewritePatternSet`, `OpAsmParser`, `OpAsmPrinter`, `Region`, `Block`, `Value`, `TypeRange`, `OpFoldResult`, `DenseElementsAttr`, `SplatElementsAttr`, and `DataLayout`.
- Dialect dependencies include `vector` ops/interfaces (`LoadOp`, `StoreOp`, `MaskedStoreOp`, `BroadcastOp`, `CreateMaskOp`, `ConstantMaskOp`, `YieldOp`, `MaskableOpInterface`), `arith` ops (`SelectOp`, arithmetic/reduction ops, `CmpIOp`, `ConstantOp`, `ConstantIndexOp`), `ub` poison matching/attrs, and shaped types (`MemRefType`, `RankedTensorType`, `VectorType`).
- Several patterns registered in `populateVectorToVectorCanonicalizationPatterns` are defined outside this chunk or only partially visible here: `MaskedLoadFolder`, `MaskedStoreFolder`, `GatherFolder`, `ScatterFolder`, and `StridedSliceConstantMaskFolder`.

## Risks and Edge Cases

- The chunk starts inside `ScatterFolder`; correctness of the all-true/unknown behavior and all-false tensor replacement depends on preceding pattern context outside this range.
- `FoldContiguousScatter` is memref-only because `MaskedStoreOp` has no tensor base support; tensor scatter canonicalization remains intentionally unavailable for contiguous offsets.
- Shape-cast mask folding only drops trailing non-scalable unit dimensions and requires dropped `create_mask` operands or `constant_mask` sizes to be exactly one. A TODO notes lack of 0-D vector support in `trimTrailingOneDims`.
- The loops that scan dropped trailing mask dimensions use unsigned `size_t` countdowns. They are guarded by nonzero drop counts and expected rank relationships, but remain sensitive to malformed size assumptions.
- Broadcast canonicalization explicitly avoids changing between duplication and stretching semantics by comparing stretching factors; this is tied to a referenced upstream issue and is a high-value invariant for future edits.
- `TransposeOp::verify` checks rank, permutation range/duplicates, and dimension sizes, but does not visibly compare scalable dimension flags for the result against the source permutation in this chunk.
- `FoldTransposeBroadcast` relies on local group checks plus an assert that direct broadcastability holds. In non-assert builds, any missed case would proceed to create a broadcast.
- `MaskOp::fold` calls `dropAllUses()` on the maskable op before moving it out. This is safe only under the expected fold replacement flow; changes around region users/yields need care.
- `CanonializeEmptyMaskOp` only handles pass-through empty masks whose result types are vectors with the same shape as the mask, because `arith.select` with vector condition requires matching vector shapes.
- `StepCompareFolder` uses `getNumElements()` and skips scalable range inference elsewhere; scalable step comparisons require caution because element counts may not model runtime scalable lanes in all contexts.
- `makeArithReduction` uses asserts or `llvm_unreachable` for invalid type/kind combinations; callers must pre-validate reduction kind and element types, as `ScanOp::verify` does for scan ops.

## Unresolved Cross-Chunk References

- Definitions for the beginning of `ScatterFolder`, `GatherFolder`, masked load/store folders, strided slice mask folding, and helper mask-format logic are outside or only partially visible in this chunk.
- Operation declarations, traits, interfaces, accessors, and generated methods come from TableGen definitions and the included generated files at the end of this source.
- The exact contracts of `MaskableOpInterface::getExpectedMaskType`, `supportsPassthru`, and the vector op ODS definitions must be checked outside this chunk for full API guarantees.
- Helper utilities such as `verifyElementTypesMatch`, `getConstantVscaleMultiplier`, `computeStrides`, `linearize`, `delinearize`, `getScalarSplatSource`, and `bubbleDownInPlaceMemorySpaceCastImpl` are referenced but not defined in the requested range.
