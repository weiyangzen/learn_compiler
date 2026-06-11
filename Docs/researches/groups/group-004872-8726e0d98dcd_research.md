## `sources/llvm-project/clang/lib/CodeGen/CGBlocks.cpp`

**Purpose.** Implements Clang IR generation for block literals, block calls, and `__block` byref storage. The file turns AST capture metadata into concrete LLVM struct layouts, helper functions, runtime calls, and ABI-compliant globals/stack objects for ObjC/C++/ARC/OpenCL block semantics.

**Important symbols and configuration.**
- `computeBlockInfo`, `initializeForBlockHeader`, `addBlockLayout`, `getCaptureFieldType`: derive block literal layout, header fields, capture ordering, padding, and field types.
- `EmitBlockLiteral`, `GenerateBlockFunction`, `EmitBlockCallExpr`, `GetAddrOfBlockDecl`: main emission path for creating a block object, its invoke function, call site lowering, and capture access inside the invoke body.
- `buildBlockDescriptor`, `buildGlobalBlock`, `getBlockDescriptorName`, `getBlockCaptureStr`, `getCopyDestroyHelperFuncName`: emit ABI metadata and canonicalized symbol names so descriptors/helpers can be reused or COMDAT-folded.
- `computeCopyInfoForBlockCapture`, `computeDestroyInfoForBlockCapture`, `pushCaptureCleanup`: map capture types to helper/runtime behavior.
- `GenerateCopyHelperFunction`, `GenerateDestroyHelperFunction`: emit escaping-block copy/dispose routines.
- `getBlockByrefInfo`, `emitByrefStructureInit`, `buildByrefHelpers`, `emitBlockByrefAddress`: emit `__block` forwarding structures and per-type byref helpers.
- Runtime hooks: `_Block_object_assign`, `_Block_object_dispose`, `_NSConcreteGlobalBlock`, `_NSConcreteStackBlock`.
- Feature switches are pervasive: `LangOpts.OpenCL`, ObjC GC vs NonGC, ARC, exceptions, pointer authentication schemas, `DisableBlockSignatureString`, Windows/COFF, `StaticClosure`, debug info, and optimization level.

**Dependencies.**
- Depends heavily on `CodeGenFunction`, `CodeGenModule`, `CGCXXABI`, `CGObjCRuntime`, `CGOpenCLRuntime`, `ConstantEmitter`, and LLVM IR/data-layout APIs.
- Uses AST traits (`BlockDecl`, `BlockExpr`, `VarDecl`, `QualType`, ObjC encoding queries, destruction/copy classification) to decide emitted ABI shape and helper behavior.

**Integration role.**
- This is the core bridge between Clang semantic capture rules and the Blocks runtime ABI.
- It coordinates multiple subsystems: type lowering, runtime symbol declaration, pointer-auth signing, EH cleanup generation, debug info emission, PGO instrumentation, and OpenCL-specific block lowering.
- `CodeGenModule::GetAddrOfGlobalBlock` and `CodeGenFunction::EmitBlockLiteral` form the main external entry points.

**Risks.**
- Highly ABI-sensitive: struct field order, padding, flags, linkage, and descriptor strings must match runtime expectations exactly.
- Many cross-product behavior branches: ARC/non-ARC, ObjC GC, OpenCL, C++ records, non-trivial C structs, pointer auth, Windows DLL rules. Small changes can break only niche targets.
- Layout code assumes packed headers and carefully computes alignment gaps; regressions here would be silent miscompiles.
- Helper naming/content dedup relies on stable capture ordering and string encoding; changes affect ODR folding and binary compatibility.

**Study notes.**
- Start with `computeBlockInfo` to understand physical layout decisions, then `EmitBlockLiteral`/`GenerateBlockFunction` for codegen flow.
- Read copy/dispose classification (`computeCopyInfoForBlockCapture` / `computeDestroyInfoForBlockCapture`) before helper generation.
- Treat `__block` support as a separate ABI layer: forwarding pointer, flags/layout metadata, helper synthesis, runtime assign/dispose.

## `sources/llvm-project/clang/lib/CodeGen/CGBlocks.h`

**Purpose.** Declares the internal data model for block codegen: block/byref flag enums, capture classification, `BlockByrefInfo`, and `CGBlockInfo`, which carries the computed layout and capture map used throughout `CGBlocks.cpp`.

**Important symbols and configuration.**
- `BlockByrefFlags`, `BlockLiteralFlags`, `BlockFieldFlag_t`: encode ABI/runtime-visible bits for block literals and `__block` storage.
- `BlockFlags`, `BlockFieldFlags`: lightweight wrappers for bit operations; these centralize flag composition and equality checks.
- `BlockCaptureEntityKind`: canonical classification of how a capture must be copied/destroyed (`CXXRecord`, ARC strong/weak, pointer-auth, non-trivial C struct, runtime block object, or none).
- `BlockByrefInfo`: describes lowered `__block` storage shape (`Type`, captured field index/offset, alignment).
- `CGBlockInfo`: central block-lowering state, including global-vs-local eligibility, helper requirements, noescape/C++/stret/layout bits, LLVM struct type, block size/alignment, and a `DenseMap` from `VarDecl*` to capture metadata.
- `CGBlockInfo::Capture`: dual representation for either indexed captured storage or rematerialized constant capture, plus field type and copy/dispose metadata.

**Dependencies.**
- Pulls in `CodeGenFunction.h`, `CodeGenTypes.h`, `CGBuilder.h`, `CGCall.h`, `CGValue.h`, and AST types for `BlockDecl`, `BlockExpr`, `QualType`, `VarDecl`, `CharUnits`.
- The header is tightly coupled to `CGBlocks.cpp`; most fields are consumed there directly.

**Integration role.**
- Serves as the shared contract between block layout computation, block invoke emission, helper generation, and capture lookup.
- The `Capture` abstraction is especially important because later codegen can uniformly query either a constant capture or a struct field capture.

**Risks.**
- Bit values are part of ABI/runtime protocol; accidental renumbering would break emitted binaries.
- `Capture` stores either an index or a raw `llvm::Value*` in `uintptr_t`; this is compact but fragile and relies on internal invariants (`Data & 1` tagging).
- `CGBlockInfo` contains mutable/derived state (`UsesStret`, capture map pointers into `SortedCaptures`); container invalidation or reordering mistakes would be dangerous.

**Study notes.**
- Read this first to decode later control flow in `CGBlocks.cpp`.
- Focus on `CGBlockInfo::Capture::makeIndex` vs `makeConstant`; many later branches hinge on that distinction.
- The comments on block and byref flags are the quickest way to understand emitted runtime layout.

## `sources/llvm-project/clang/lib/CodeGen/CGBuilder.h`

**Purpose.** Defines `CGBuilderTy`, Clang’s `llvm::IRBuilder` wrapper that preserves alignment, element type, non-nullness, and related address metadata through IR construction. It gives codegen paths a safer, target-aware API over raw LLVM pointer operations.

**Important symbols and configuration.**
- `CGBuilderInserter`: redirects instruction insertion through `CodeGenFunction::InsertHelper`, ensuring metadata and codegen-side bookkeeping are attached consistently.
- `CGBuilderTy`: extends `IRBuilder` with `Address`-aware helpers for loads/stores, GEPs, casts, memcpy/memmove/memset, atomics, and debug-preserving access operations.
- Key APIs used by block codegen include `CreateLoad(Address)`, `CreateStore(..., Address)`, `CreateStructGEP`, `CreateConstArrayGEP`, `CreateConstInBoundsGEP`, `CreatePointerBitCastOrAddrSpaceCast`, and `CreateMemCpy`.
- The builder keeps a `CodeGenTypeCache` reference so integer/pointer sizes and alignments come from the current target `DataLayout`.

**Dependencies.**
- Depends on `Address`, `CodeGenModule`, `CodeGenFunction`, LLVM IRBuilder/DataLayout/GEP helpers, and Clang `CharUnits`.
- `CGBlocks.cpp` relies on it heavily for field projection and aligned load/store correctness.

**Integration role.**
- This header is foundational infrastructure rather than blocks-specific logic, but it materially shapes how block lowering is written: block code can manipulate `Address` values instead of constantly recomputing offsets and alignments.
- It is one of the key abstractions keeping Clang codegen target-correct while still emitting ordinary LLVM IR.

**Risks.**
- Wrong element type or alignment propagation here would cause broad silent miscompilation across codegen, not just blocks.
- Some helpers intentionally hide raw LLVM APIs; callers that bypass them can lose address metadata and produce inconsistent IR.
- Methods that force raw pointers when offsets exist (`emitRawPointer`, casts) are subtle and require care around address spaces and pointer authentication metadata.

**Study notes.**
- Understand `Address`-aware `CreateStructGEP` and `CreateLoad` first; those are the most common primitives in `CGBlocks.cpp`.
- This file is best read as infrastructure for preserving layout invariants from AST lowering into LLVM IR.
