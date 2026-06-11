## `sources/llvm-project/llvm/lib/IR/BasicBlock.cpp`
- Purpose: implements `llvm::BasicBlock` behavior for IR block ownership, CFG queries, instruction ordering, block splitting/splicing, and the newer debug-info record model (`DbgMarker`/`DbgRecord`).
- Important symbols: `createMarker()`, `convertToNewDbgValues()`, `convertFromNewDbgValues()`, `getFirstNonPHI*()` family, `splitBasicBlock()`, `splitBasicBlockBefore()`, `replacePhiUsesWith()`, `replaceSuccessorsPhiUsesWith()`, `spliceDebugInfo*()`, `flushTerminatorDbgRecords()`, `renumberInstructions()`, trailing debug-record accessors via `LLVMContextImpl`.
- Dependencies: relies on IR node types from `Instructions.h`, CFG iterators from `CFG.h`, debug program support from `DebugProgramInstruction.h`, intrinsics/debug intrinsics, and `LLVMContextImpl` for per-block trailing debug records. Symbol table/list behavior is tied to `SymbolTableListTraits`.
- Integration role: this is core block mutation infrastructure used by most IR-building and optimization passes. It preserves PHI correctness, parent/symbol-table bookkeeping, and debug-info placement while blocks are inserted, removed, split, moved, or spliced.
- Risks: debug-record handling is subtle and stateful; iterator head/tail bits encode semantic intent for whether adjacent debug records move, so misuse can silently reorder debug info. Several routines assume canonical IR shapes (`return`-terminated musttail/deopt patterns, no trailing records after conversion back). Destructor behavior for taken block addresses rewrites `BlockAddress` users, so lifetime bugs here would be severe.
- Study notes: read this in three passes: block ownership/lifetime, CFG/PHI utilities, then debug-info migration/splice logic. The long `spliceDebugInfo*()` comments are effectively the design spec for the new debug-record transport semantics.

## `sources/llvm-project/llvm/lib/IR/BuiltinGCs.cpp`
- Purpose: defines built-in `GCStrategy` subclasses and registers them in the runtime GC registry.
- Important symbols: `ErlangGC`, `OcamlGC`, `ShadowStackGC`, `StatepointGC`, `CoreCLRGC`, static `GCRegistry::Add<...>` registrations, and `linkAllBuiltinGCs()`.
- Dependencies: uses `GCStrategy`, `GCRegistry`, pointer/address-space inspection via `PointerType`, and RTTI helpers from `Casting.h`.
- Integration role: provides named collector strategies discoverable at runtime by frontends/passes. `StatepointGC` and `CoreCLRGC` explicitly enable `UseStatepoints`/`UseRS4GC` and disable old `gc.root` lowering knobs.
- Risks: `isGCManagedPointer()` hardcodes `addrspace(1)` for both statepoint examples; this is documented as example behavior, but consumers must not treat it as a universal policy. Registration depends on static initialization order within the linked library.
- Study notes: this file is intentionally thin; the interesting behavior is in downstream lowering/printer code named in comments and in generic `GCStrategy` consumers.

## `sources/llvm-project/llvm/lib/IR/CMakeLists.txt`
- Purpose: builds the `LLVMCore` component library for the IR layer.
- Important configuration: includes `BasicBlock.cpp`, `BuiltinGCs.cpp`, `Comdat.cpp`, `ConstantFPRange.cpp`, `ConstantFold.cpp`, `ConstantRange.cpp`, `ConstantRangeList.cpp`; sets `ADDITIONAL_HEADER_DIRS` to `llvm/IR`; uses precompiled header `llvm/IR/pch.h`; depends on generated targets `analysis_gen` and `intrinsics_gen`.
- Dependencies/linkage: links pthreads via `${LLVM_PTHREAD_LIB}` and LLVM components `BinaryFormat`, `Demangle`, `Remarks`, `Support`, `TargetParser`.
- Integration role: this is the build manifest tying the IR implementation set into the `LLVMCore` library; it also exposes that constant folding/range analysis/debug-info support live in the same core component.
- Risks: generated dependencies (`analysis_gen`, `intrinsics_gen`) imply build-order coupling; missing generated headers would break this component. PCH use can hide include hygiene issues until configuration changes.
- Study notes: useful as a map of neighboring IR implementation files and external link dependencies when tracing cross-file behavior.

## `sources/llvm-project/llvm/lib/IR/Comdat.cpp`
- Purpose: implements `Comdat` basics plus C API wrappers in `llvm-c/Comdat.h`.
- Important symbols: `Comdat` move/default constructors, `getName()`, `addUser()`, `removeUser()`, `LLVMGetOrInsertComdat()`, `LLVMGetComdat()`, `LLVMSetComdat()`, `LLVMGetComdatSelectionKind()`, `LLVMSetComdatSelectionKind()`.
- Dependencies: touches `Module`, `GlobalObject`, `Value`, `StringMapEntry`, and C API `wrap`/`unwrap` bridging.
- Integration role: connects IR-level COMDAT groups to globals and exposes selection-kind control to embedders using the C API.
- Risks: C API assumes the `LLVMValueRef` given to `LLVMGetComdat`/`LLVMSetComdat` unwraps to `GlobalObject`; wrong-type callers will fail via LLVM casting rules. Selection-kind conversion must stay in sync with both C and C++ enums.
- Study notes: behavior here is mostly glue; real COMDAT semantics live in object emission/linker interaction, not in this file.

## `sources/llvm-project/llvm/lib/IR/ConstantFPRange.cpp`
- Purpose: implements floating-point abstract ranges with inclusive `[Lower, Upper]` bounds plus explicit QNaN/SNaN membership bits.
- Important symbols: constructors for empty/full/singleton/NaN-only ranges, `makeAllowedFCmpRegion()`, `makeSatisfyingFCmpRegion()`, `makeExactFCmpRegion()`, `contains()`, `classify()`, set operations `intersectWith()`/`unionWith()`, transforms `abs()`, `negate()`, `cast()`, arithmetic `add()`/`sub()`/`mul()`/`div()`, `flushDenormals()`.
- Dependencies: built on `APFloat`, `FCmpInst::Predicate`, `FPClassTest`, and denormal-mode enums from `FloatingPointMode.h`.
- Integration role: provides FP range reasoning for analyses/transforms that need conservative value sets, especially around `fcmp`, NaN propagation, infinities, zeros, and denormal handling.
- Risks: semantics are intentionally conservative but still intricate: `-0` and `+0` are ordered specially by `strictCompare()`, NaN membership is tracked outside interval bounds, and several operations reason via sign-split approximations rather than exact sets. `cast()` returns full range on invalid conversion or NaN emergence, which may abruptly lose precision.
- Study notes: the core model is “interval over non-NaNs + NaN flags.” Pay special attention to helper functions `extendZeroIfEqual()`, `setNaNField()`, `removeInf()`, and `splitPosNeg()` because they encode most of the corner-case policy.

## `sources/llvm-project/llvm/lib/IR/ConstantFold.cpp`
- Purpose: implements IR-layer constant folding without target-dependent `DataLayout`, covering casts, selects, vector ops, aggregates, arithmetic, comparisons, and trivial GEP folding.
- Important symbols: `ConstantFoldCastInstruction()`, `FoldBitCast()`, `ConstantFoldSelectInstruction()`, `ConstantFoldExtractElementInstruction()`, `ConstantFoldInsertElementInstruction()`, `ConstantFoldShuffleVectorInstruction()`, `ConstantFoldUnaryInstruction()`, `ConstantFoldBinaryInstruction()`, `ConstantFoldCompareInstruction()`, `ConstantFoldGetElementPtr()`, plus helpers `foldConstantCastPair()` and `evaluateICmpRelation()`.
- Dependencies: uses core IR constants/types/operators, `PatternMatch`, `APInt`/`APSInt`, and some module/global inspection for pointer/global comparison folding and alignment-based `and` simplification.
- Integration role: backs `ConstantExpr::get*` creation and other IR simplifications. It is the target-independent front line before more powerful analysis-side constant folding.
- Risks: poison/undef rules are nontrivial and intentionally encoded per-op; changing them can alter IR semantics broadly. Some folds are deliberately refused without target data (`PPC_FP128`, pointer-int/address-space casts, many GEP cases). Vector handling distinguishes fixed vs scalable vectors and may bail out for scalable cases.
- Study notes: read with three themes in mind: poison/undef propagation policy, elementwise vector folding strategy, and pointer/global comparison heuristics. `evaluateICmpRelation()` is especially important for nontrivial pointer constant comparisons.

## `sources/llvm-project/llvm/lib/IR/ConstantRange.cpp`
- Purpose: implements integer abstract interpretation ranges using half-open modular intervals `[Lower, Upper)`, including wrapped/full/empty encodings and a large library of arithmetic/predicate/intrinsic transforms.
- Important symbols: constructors and predicates (`isFullSet()`, `isEmptySet()`, `isWrappedSet()`, signed/unsigned min/max accessors), comparison-region builders (`makeAllowedICmpRegion()`, `makeSatisfyingICmpRegion()`, `makeExactICmpRegion()`), cast/extend/truncate operations, `binaryOp()`/`overflowingBinaryOp()`, intrinsic dispatch, arithmetic families (`add`, `sub`, `multiply`, div/rem, shifts, bitwise ops, saturating ops), overflow queries, `ctlz`/`cttz`/`ctpop`, metadata import `getConstantRangeFromMetadata()`.
- Dependencies: heavily uses `APInt`, `KnownBits`, compare/instruction enums, LLVM intrinsics metadata, and helper utilities like `APIntOps`.
- Integration role: this is a central value-range engine for many optimizer analyses and transforms. It converts predicates, no-wrap flags, and intrinsic semantics into conservative integer domains.
- Risks: representation is subtle: `Lower == Upper` means either empty or full depending on sentinel value, and many operations branch on wrapped vs nonwrapped forms. Signed and unsigned reasoning coexist, sometimes yielding preferred-range heuristics rather than exact answers. Some unions/intersections intentionally overapproximate when exact cyclic-set representation would require multiple intervals.
- Study notes: first internalize the encoding rules and `getUnsignedMin/Max` vs `getSignedMin/Max`. Then study predicate-region builders, then arithmetic/no-wrap logic. Comments around multiply, truncation, and set intersection/union explain where approximation enters.

## `sources/llvm-project/llvm/lib/IR/ConstantRangeList.cpp`
- Purpose: implements `ConstantRangeList`, an ordered list of disjoint non-wrapping `ConstantRange` intervals.
- Important symbols: `isOrderedRanges()`, validated factory `getConstantRangeList()`, mutators `insert()` and `subtract()`, set ops `unionWith()` and `intersectWith()`, and `print()`/`dump()`.
- Dependencies: depends on `ConstantRange`, `APIntOps`, `SmallVector`, and signed-order comparisons on range bounds.
- Integration role: represents multi-interval value sets that `ConstantRange` alone cannot express exactly; operations preserve sorted non-overlapping intervals rather than cyclic single-range encoding.
- Risks: this type explicitly rejects full-set and wrapped ranges in insertion/subtraction paths, so callers must normalize beforehand. Ordering and overlap checks are signed (`slt`/`sle`/`sge`), which is a deliberate policy that differs from `ConstantRange`’s modular unsigned containment logic.
- Study notes: useful contrast with `ConstantRange`: list operations are simpler because intervals are strictly ordered and non-wrapping. `insert()` and `subtract()` are the main invariants-preserving routines to study.
