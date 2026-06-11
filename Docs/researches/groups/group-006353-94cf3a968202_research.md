## `sources/llvm-project/llvm/lib/IR/SafepointIRVerifier.cpp`
Purpose: verifies LLVM IR invariants around `gc.statepoint`, specifically illegal use of unrelocated GC pointers after safepoints. It is a post-insertion and post-transform sanity check, not a full semantic proof.

Important symbols/configuration:
- `PrintOnly`: `cl::opt<bool>` test mode; emits diagnostics instead of aborting.
- `CFGDeadness`: computes dead blocks and dead edges without mutating CFG, using dominator reachability plus constant conditional branch propagation.
- `BasicBlockState`: per-block dataflow state with `AvailableIn`, `AvailableOut`, `Contribution`, and `Cleared` for safepoint-clearing blocks.
- `getBaseType`, `BaseType`: classify pointer provenance as `NonConstant`, `ExclusivelyNull`, or other constant-derived; this drives legal compare exceptions.
- `GCPtrTracker`: main dataflow engine. Tracks relocated values, valid unrelocated defs, and poisoned defs.
- `InstructionVerifier`: reports invalid uses; special-cases PHIs and `CmpInst`.
- `isGCPointerType`: hardcodes GC heap as addrspace(1), explicitly matching the example GC model.

Dependencies:
- Dominator-based reasoning (`DominatorTree`, reverse postorder).
- Statepoint IR constructs (`GCStatepointInst`, `GCRelocateInst`).
- Type inspection helpers (`containsGCPtrType`) across pointers/vectors/arrays/structs.
- Legacy and new PM integration via `FunctionPass` and `SafepointIRVerifierPass`.

Integration role:
- Runs as an IR verification pass after safepoint insertion or later transforms.
- Models safepoints as clearing availability of relocated GC pointers, then checks whether subsequent uses only reference available/relocated values or explicitly allowed unrelocated comparisons.
- Supports both legacy pass creation and direct helper `verifySafepointIR(Function&)`.

Risks:
- The verifier is intentionally sufficient-not-necessary, so legal code may still trigger false positives.
- There is a documented unresolved false-positive case around PHI “generations” after control-flow merges.
- `select` poisoning/unrelocated handling is explicitly marked TODO.
- Correctness relies on addrspace(1) convention; other collectors need matching policy.
- Dataflow mutates `AvailableIn` destructively during verification, so `GCPtrTracker::verifyFunction` consumes the tracker by rvalue.

Study notes:
- Read this as a three-state pointer lattice: relocated, unrelocated, poisoned.
- The dead-edge handling matters for PHI legality; it avoids validating infeasible incoming paths.
- `transferInstruction` is the core semantic model: statepoint clears availability, GC-typed defs add availability.
- Compare handling is the main escape hatch for reorderable, non-dereferencing uses.

## `sources/llvm-project/llvm/lib/IR/Statepoint.cpp`
Purpose: tiny utility layer for recognizing and decoding statepoint-related function attributes.

Important symbols/configuration:
- `isStatepointDirectiveAttr(Attribute)`: identifies `"statepoint-id"` and `"statepoint-num-patch-bytes"`.
- `parseStatepointDirectivesFromAttrs(AttributeList)`: parses those string attributes into `StatepointDirectives`.

Dependencies:
- `llvm/IR/Statepoint.h` definitions for `StatepointDirectives`.
- Attribute parsing through `AttributeList::getFnAttr` and integer decoding from strings.

Integration role:
- Bridges textual function attributes into structured statepoint metadata consumed elsewhere in IR/statepoint lowering.

Risks:
- Silent fallback on parse failure: malformed strings simply leave default fields unset.
- Only function attributes are inspected; no validation beyond integer parse.

Study notes:
- This file is intentionally narrow; the interesting contract is the attribute spelling and numeric encoding.

## `sources/llvm-project/llvm/lib/IR/StructuralHash.cpp`
Purpose: computes stable structural hashes for functions, globals, and modules, used for IR change detection and merge-style similarity.

Important symbols/configuration:
- `StructuralHashImpl`: stateful hasher with `Hash`, `DetailedHash`, optional operand-ignore support.
- Header constants: `BlockHeaderHash`, `FunctionHeaderHash`, `GlobalHeaderHash` ensure partition boundaries affect hashes.
- `hashType`, `hashAPInt`, `hashAPFloat`, `hashConstant`, `hashInstruction`: layered hashing primitives.
- `IgnoreOperandFunc`, `IndexInstrMap`, `IndexOperandHashMapType`: support “hash with ignored operands” and capture ignored operand hashes by instruction/operand index.
- Public entry points: `StructuralHash(Function)`, `StructuralHash(GlobalVariable)`, `StructuralHash(Module)`, `StructuralHashWithDifferences`.

Dependencies:
- IR traversal (`Function`, `BasicBlock`, `Instruction`, `Module`).
- Constant taxonomy including globals, constant data strings, `BlockAddress`, `DSOLocalEquivalent`.
- `stable_hash` utilities from the corresponding header.

Integration role:
- For functions, traverses CFG in DFS-like successor order starting at entry, mirroring `FunctionComparator` ordering assumptions.
- Non-detailed mode mainly hashes opcode sequence and high-level function shape.
- Detailed mode includes types, compare predicates, and operand hashes, with optional selective operand elision.

Risks:
- Traversal is order-sensitive to CFG successor ordering, not canonical CFG equivalence.
- Module/global hashing is intentionally shallow in places; global values often hash by name rather than full initializer structure.
- Some constant kinds are skipped “for simplicity”, so semantic differences may be ignored.
- `IndexInstruction` numbering depends on encounter order, which is stable for a given traversal but not canonical across structurally equivalent reorderings.

Study notes:
- There are effectively two products here: coarse structural hashing and “hash plus ignored-operand evidence”.
- The comments explain the design target well: this is not a semantic equivalence proof, it is a practical structural fingerprint.

## `sources/llvm-project/llvm/lib/IR/SymbolTableListTraitsImpl.h`
Purpose: template implementation of symbol-table-aware intrusive list mutations for IR containers.

Important symbols/configuration:
- `invalidateParentIListOrdering`: generic no-op, specialized for `BasicBlock*`.
- `setSymTabObject`: updates all named elements when the owning symbol table changes.
- `addNodeToList`, `removeNodeFromList`, `transferNodesFromList`: parent/symbol-table maintenance hooks for ilist operations.

Dependencies:
- `SymbolTableListTraits` and `ValueSymbolTable`.
- Assumes contained elements expose `getParent`, `setParent`, `hasName`, `getValueName`.

Integration role:
- Ensures instructions/basic blocks/arguments remain correctly parented and correctly registered in the enclosing `ValueSymbolTable` during insertion, removal, or transfer.
- Preserves symbol table consistency across moves between different owning IR nodes.

Risks:
- Subtle correctness depends on calling these hooks for every list mutation.
- `transferNodesFromList` distinguishes same-owner reorder from cross-owner transfer; missing that distinction would corrupt names or parent fields.
- Ordering invalidation is explicit and only specialized for some parent types.

Study notes:
- This is list-operations plumbing, but it is central to IR name ownership and parent consistency.

## `sources/llvm-project/llvm/lib/IR/Type.cpp`
Purpose: main implementation of LLVM IR type system operations and type uniquing.

Important symbols/configuration:
- Primitive type factories: `Type::getVoidTy`, `getIntNTy`, `getByteNTy`, `getPointerTo`, etc.
- Query logic: `isScalableTy`, `containsNonGlobalTargetExtType`, `containsNonLocalTargetExtType`, `getPrimitiveSizeInBits`, `canLosslesslyBitCastTo`, `isFirstClassType`, `isEmptyTy`.
- `IntegerType::get`, `ByteType::get`: uniqued non-primitive scalar types.
- `FunctionType::get`: uniqued function type factory with return/argument validation.
- `StructType`: supports literal vs named structs, body setting, recursion checks, name interning, sized/scalable-target-ext caching.
- `ArrayType`, `VectorType`, `FixedVectorType`, `ScalableVectorType`, `PointerType`: uniqued derived types and validity checks.
- `TargetExtType`: extensible target-defined type with parameter validation and property/layout derivation.
- Special target-ext handling in `getTargetTypeInfo` for SPIR-V, AArch64 SVE, RISC-V tuple, DirectX, AMDGPU, and test-only vector-element type.

Dependencies:
- `LLVMContextImpl` for all type uniquing tables and allocation.
- APFloat/APInt semantics, `TypeSize`, RISCV target parser constants.
- Many derived type classes and target-extension conventions.

Integration role:
- Core IR canonicalization layer: every type constructor interns into context-owned storage.
- Encodes legality rules used throughout IR building, verification, codegen interfaces, and target extension support.
- Connects target extension names to LLVM-level layout/properties such as `CanBeGlobal`, `CanBeLocal`, `CanBeVectorElement`, `IsTokenLike`.

Risks:
- Multiple caches are memoized in subclass bits; any mutation paths must preserve those invariants.
- `StructType::setName` may rename on collisions, so requested names are not guaranteed exact.
- Pointer model is mixed: opaque `PointerType` is primary, while `TypedPointerType` still exists separately; many helpers explicitly reject typed pointers as values.
- Target extension semantics are string-name driven; incorrect names/parameter shapes cause runtime errors or default-to-void layout behavior.

Study notes:
- The most important architectural point is context-level uniquing plus subclass-bit memoization.
- `ByteType` is nonstandard compared to upstream historical LLVM mental models; treat it as a first-class scalar family parallel to integers in this tree.
- `TargetExtType` is where target-specific IR surface area enters the generic type system.

## `sources/llvm-project/llvm/lib/IR/TypeFinder.cpp`
Purpose: discovers struct types reachable from a module’s IR, constants, metadata, and attributes.

Important symbols/configuration:
- `TypeFinder::run(const Module&, bool onlyNamed)`: top-level traversal.
- `OnlyNamed`, `VisitedConstants`, `VisitedTypes`, `VisitedMetadata`, `VisitedAttributes`, `StructTypes`: deduplication and output state.
- `incorporateType`, `incorporateValue`, `incorporateMDNode`, `incorporateAttributes`: recursive walkers.

Dependencies:
- Full-module traversal over globals, aliases, ifuncs, functions, instructions, metadata, debug records, and attributes.
- Special handling for `GetElementPtrInst` source element types, `AllocaInst` allocated types, `CallBase` attributes, `MetadataAsValue`, `ValueAsMetadata`, `DIArgList`, `DbgVariableRecord`.

Integration role:
- Collects type information that is not obvious from direct type references alone, especially when types are hidden in constants, metadata, or attributes.
- Likely used by bitcode writing/linking/analysis paths that need a closed set of referenced struct types.

Risks:
- Output ordering is visitation-driven, not obviously canonical.
- Only struct types are accumulated in `StructTypes`, even though traversal touches all types.
- Correctness depends on covering all “hidden type” locations; debug/metadata evolution can create maintenance burden.

Study notes:
- This file is mostly about coverage completeness, not complex algorithms.
- The metadata and debug-record paths are the main places where older mental models may miss hidden type reachability.

## `sources/llvm-project/llvm/lib/IR/TypedPointerType.cpp`
Purpose: implements uniqued typed pointer types.

Important symbols/configuration:
- `TypedPointerType::get(Type *EltTy, unsigned AddressSpace)`: context-uniqued factory keyed by pointee type plus address space.
- Constructor stores pointee in `ContainedTys` and address space in subclass data.
- `isValidElementType`: forbids `void`, `label`, `metadata`, `token`, `x86_amx`.

Dependencies:
- `LLVMContextImpl` uniquing table `ASTypedPointerTypes`.
- `llvm/IR/TypedPointerType.h`.

Integration role:
- Provides the representation for typed pointers in this codebase, though other files show the broader IR strongly prefers opaque `PointerType` for actual values.

Risks:
- Tension with the rest of IR: `Value.cpp::checkType` asserts values cannot have typed pointer scalar types.
- Validity rules are parallel to `PointerType` and can drift if not maintained consistently.

Study notes:
- Treat this as a type-system artifact with restricted runtime use, not the normal value-carrying pointer representation.

## `sources/llvm-project/llvm/lib/IR/Use.cpp`
Purpose: low-level implementation of `Use`, the edge object linking `User` operands to `Value` use-lists.

Important symbols/configuration:
- `Use::swap`: swaps two uses while repairing intrusive use-list backpointers.
- `Use::getOperandNo`: computes operand index by pointer arithmetic against `User::op_begin()`.
- `Use::zap`: destroys a range of `Use` objects and optionally frees storage.

Dependencies:
- `User` layout guarantees and operand array contiguity.
- Intrusive use-list invariants via `Val`, `Next`, `Prev`.

Integration role:
- Fundamental memory and bookkeeping primitive for operand management throughout LLVM IR.

Risks:
- Pointer/backpointer manipulation is fragile; correctness depends on exact invariants.
- `getOperandNo` assumes the `Use` belongs to the current user’s contiguous operand buffer.

Study notes:
- Small file, but this is core IR ownership machinery; mistakes here would corrupt all use-def chains.

## `sources/llvm-project/llvm/lib/IR/User.cpp`
Purpose: implements `User`, the `Value` subclass that owns operands and manages operand storage layouts.

Important symbols/configuration:
- `replaceUsesOfWith`: replaces matching operands, with extra handling for `DbgVariableIntrinsic` location operands.
- Hung-off use management: `allocHungoffUses`, `growHungoffUses`.
- Descriptor support via co-allocated `DescriptorInfo` and `getDescriptor`.
- `isDroppable`: currently true for selected intrinsics like `assume`, `pseudoprobe`, `experimental_noalias_scope_decl`.
- Custom allocation paths:
  - `allocateFixedOperandUser`
  - `operator new` overloads for intrusive operands, intrusive operands + descriptor, and hung-off operands
- Destructor/operator delete logic reconstructs original allocation base depending on storage mode.

Dependencies:
- `Use` storage semantics and `Value`/`Constant` hierarchy.
- Intrinsic classification.
- Operand layout markers (`IntrusiveOperandsAllocMarker`, etc.) from headers.

Integration role:
- Central memory-management layer for all operand-owning IR nodes.
- Supports multiple operand storage strategies to balance compactness and flexibility.

Risks:
- Allocation/destruction logic is highly layout-sensitive.
- Special handling for `ConstantData` in destructor/delete is an important ABI-like memory contract.
- `growHungoffUses` copies raw trailing “extra values” bytes; subclasses depend on this exact convention.

Study notes:
- The critical concept is that `User` instances may embed operands before the object or point to separately allocated operand arrays.
- Debug intrinsic operands are not purely normal operands; replacement logic explicitly reaches into debug location records.

## `sources/llvm-project/llvm/lib/IR/VFABIDemangler.cpp`
Purpose: parses Vector Function ABI mangled names, validates them against scalar signatures, and constructs vector-function metadata/types.

Important symbols/configuration:
- Parser helpers: `tryParseISA`, `tryParseMask`, `tryParseVLEN`, `tryParseParameter`, `tryParseAlign`.
- `ParseRet`: tri-state parser result (`OK`, `None`, `Error`).
- ISA decoding supports LLVM internal, AdvancedSIMD, SVE, RVV, SSE/AVX/AVX2/AVX512.
- Linear/uniform/vector parameter decoding maps to `VFParamKind`.
- Scalable VF inference:
  - `getElementCountForTy`
  - `getScalableECFromSignature`
- Main entry: `VFABI::tryDemangleForVFABI`.
- Helpers:
  - `getVectorVariantNames`
  - `createFunctionType`
  - `setVectorVariantNames`
  - `VFShape::hasValidParameterList`

Dependencies:
- `VFABIDemangler.h` data types (`VFInfo`, `VFShape`, `VFParameter`, `VFISAKind`).
- `VectorTypeUtils` for return-type vectorization and struct handling.
- Module symbol lookup for validating redirections / variant existence.

Integration role:
- Converts ABI strings from call attributes into structured vectorization metadata.
- Used to discover vector variants attached to callsites and to synthesize vector function signatures.

Risks:
- Parsing is permissive in some ISA cases but strict on signature/parameter count alignment.
- Scalable vector support is limited to SVE/RVV and inferred heuristically from scalar element types.
- Redirection handling is subtle: for parenthesized custom vector names, `VectorName` is reassigned from the remaining substring after trimming.
- `VFShape::hasValidParameterList` allows global predicate anywhere, while earlier assertions in demangling require it last after masked augmentation; consumers should respect the stricter construction path.

Study notes:
- The parser is token-based and incremental; read it in mangling order `_ZGV<isa><mask><vlen><params>_<scalar>(redir?)`.
- The interesting semantic work is not parsing but validating scalable VF from signature element widths.

## `sources/llvm-project/llvm/lib/IR/Value.cpp`
Purpose: main implementation of LLVM IR `Value`, including naming, use-list operations, RAUW, pointer stripping, pointer facts, and value-handle notifications.

Important symbols/configuration:
- `UseDerefAtPointSemantics`: hidden command-line flag affecting dereferenceability/freedom reasoning.
- `checkType`: rejects null types and typed pointer scalar types for values.
- Lifetime/name APIs: destructor checks, `deleteValue`, `destroyValueName`, `setNameImpl`, `takeName`, `getNameOrAsOperand`.
- Use queries and manipulations: `hasNUses*`, `hasOneUser`, undroppable-use helpers, `dropDroppableUses`, `dropDroppableUse`.
- RAUW path: `doRAUW`, `replaceAllUsesWith`, `replaceNonMetadataUsesWith`, `replaceUsesWithIf`, `replaceUsesOutsideBlock`.
- Pointer normalization: `stripPointerCasts*`, `stripAndAccumulateConstantOffsets`, `getPointerOffsetFrom`.
- Pointer fact queries: `canBeFreed`, `getPointerDereferenceableBytes`, `getPointerAlignment`.
- `DoPHITranslation`, `reverseUseList`, `isSwiftError`.
- `ValueHandleBase` internals: intrusive handle lists, reallocation repair, delete/RAUW notifications.

Dependencies:
- Almost every core IR abstraction: `Use`, `User`, constants, instructions, metadata, debug info, data layout, typed pointers, value symbol tables, value handles.
- GC-specific logic in `canBeFreed` knows about `"statepoint-example"` and addrspace(1).

Integration role:
- This is the behavioral center of SSA value identity in LLVM IR.
- Provides canonical utilities used by analyses, optimizations, symbol management, debug preservation, and alias/pointer reasoning.
- `ValueHandleBase` mechanisms let external references track deletion/RAUW safely.

Risks:
- Many APIs rely on subtle invariants: matching types in RAUW, no self-containing replacement graphs, valid use-lists, and correct metadata propagation.
- Pointer stripping/offset accumulation intentionally stop at many cases; callers must not overinterpret results.
- `canBeFreed` mixes generic reasoning with collector-specific special-casing.
- `dropDroppableUse` only knows how to rewrite `llvm.assume`-style droppable users; others are unreachable.

Study notes:
- The most important split is between pure SSA use-def maintenance and higher-level pointer reasoning utilities living on the same class.
- `ValueHandleBase` is effectively a second observer graph on top of normal use-lists.

## `sources/llvm-project/llvm/lib/IR/ValueSymbolTable.cpp`
Purpose: implements the name-to-`Value` symbol table used by modules/functions for named IR objects.

Important symbols/configuration:
- Destructor asserts the table is empty in debug builds.
- `makeUniqueName`: collision resolver using incrementing `LastUnique`; appends `.` except on NVPTX where PTX identifier rules forbid it.
- `reinsertValue`: inserts existing named value or renames on conflict.
- `removeValueName`, `createValueName`, debug `dump`.

Dependencies:
- `Value`, `GlobalValue`, `Module`, target triple parsing for NVPTX special case.
- Underlying `vmap` and `ValueName` ownership.

Integration role:
- Central authority for uniquing visible IR names inside a given symbol scope.
- Supports rename-on-insert semantics used by `Value::setName`, list-trait transfers, and parent changes.

Risks:
- Requested names are not stable under collision; callers must tolerate renaming.
- Max-name-size truncation can cause more collisions and repeated retries.
- NVPTX target-specific naming behavior changes ABI-demangling friendliness by design.

Study notes:
- This is about name hygiene, not semantic identity. LLVM values remain pointer-identity objects even when names change.

## `sources/llvm-project/llvm/lib/IR/VectorTypeUtils.cpp`
Purpose: helper utilities for transforming between scalar-struct and vector-struct forms.

Important symbols/configuration:
- `toVectorizedStructTy`: converts unpacked literal scalar struct to same-shape vector struct for a given `ElementCount`.
- `toScalarizedStructTy`: converts unpacked literal vector struct back to scalar element types.
- `isVectorizedStructTy`: checks unpacked literal structs whose elements are all vectors with matching `ElementCount`.
- `canVectorizeStructTy`: checks unpacked literal structs whose scalar elements are legal vector element types.

Dependencies:
- `VectorType::get`, `StructType::get`, `isUnpackedStructLiteral`, and `map_to_vector`.

Integration role:
- Shared utility for vector ABI and vectorization-related code that needs consistent struct-lane lifting/lowering.

Risks:
- Only supports unpacked literal structs; named, packed, opaque, or empty structs are rejected or treated as non-vectorizable.
- Assumes element-wise vectorization is valid solely from type legality, not semantic layout conventions beyond literal unpacked form.

Study notes:
- Small file, but it encodes a specific policy: “vectorizable struct” means structural element-wise lifting with uniform lane count.
