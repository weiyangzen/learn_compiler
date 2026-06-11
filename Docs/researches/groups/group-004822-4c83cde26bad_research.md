## `sources/llvm-project/clang/lib/AST/ByteCode/Compiler.h`
Purpose: Declares the core `Compiler<Emitter>` template that lowers Clang AST nodes into either bytecode (`ByteCodeEmitter`) or immediate evaluation actions (`EvalEmitter`) for the constexpr VM.

Important symbols/configuration: `Compiler<Emitter>` inherits `ConstStmtVisitor` and the emitter; large `Visit*` surface covers expression/statement lowering; `InitLink` models initializer target chains (`This`, `Field`, `Temp`, `Decl`, `Elem`, `RVO`, `InitList`, `DIE`); `VarCreationState` distinguishes success/failure/not-created; `ScopeKind` and RAII scopes (`VariableScope`, `LocalScope`, `InitLinkScope`, `InitStackScope`, `SourceLocScope`, etc.) encode lifetime, cleanup, and control-flow-sensitive state.

Dependencies: Tight coupling to `Context`, `Program`, `Record`, `Descriptor`, `PrimType`, Clang AST classes, and emitter APIs such as label creation, local allocation, destruction emission, and constant emission.

Integration role: This is the front-end of the interpreter pipeline. `Context` creates `Compiler<ByteCodeEmitter>` to compile functions and `Compiler<EvalEmitter>` to walk/evaluate AST directly with the same lowering logic.

Risks: Header exposes a very large and stateful compiler surface; correctness depends on flags like `DiscardResult`, `ToLValue`, `Initializing`, `InitStackActive`, and `VariablesAreConstexprUnknown` being maintained consistently across nested visits. Scope cleanup is RAII-driven, so mismatched control-flow assumptions can easily create lifetime bugs.

Study notes: Focus first on `visit()`, `visitInitializer()`, local allocation APIs, `LabelInfoStack`, and the RAII scope helpers; those explain how AST lowering tracks storage, branches, and destruction.

## `sources/llvm-project/clang/lib/AST/ByteCode/Context.cpp`
Purpose: Implements `Context`, the top-level execution/compilation coordinator for the constexpr VM.

Important symbols/configuration: `isPotentialConstantExpr`, `evaluateAsRValue`, `evaluate`, `evaluateAsInitializer`, `evaluateString`, `evaluateStrlen`, and `tryEvaluateObjectSize` are the public entry points; `classify(QualType)` maps Clang types to `PrimType`; `Run` builds an `InterpFrame` and invokes `Interpret`; `getOrCreateFunction` materializes `Function` metadata including RVO/`this` handling and parameter descriptors.

Dependencies: Uses `Compiler<ByteCodeEmitter>` and `Compiler<EvalEmitter>`, `Program`, `InterpStack`, `InterpFrame`, `Pointer`, `Descriptor`, Clang target info, and AST helpers like `isLambdaCallOperator`.

Integration role: Sits between Clang semantic evaluation requests and the bytecode subsystem. It caches one `Program`, shares an `InterpStack` across evaluations, and knows how to compile function signatures and invoke the interpreter.

Risks: Stack cleanup is manual and highly state-sensitive; several paths call `cleanup()` plus `clearTo()` and rely on recursion checks. `classify()` intentionally collapses many types to `PT_Ptr` or `nullopt`, so downstream code must handle composite/vector/complex/fixed-point cases explicitly. `getOrCreateFunction` rejects partially formed declarations and incomplete lambda metadata.

Study notes: Read `getOrCreateFunction` closely for calling convention details, then `evaluateStringRepr` and `evaluateString` for pointer-based memory inspection patterns used elsewhere.

## `sources/llvm-project/clang/lib/AST/ByteCode/Context.h`
Purpose: Declares the public execution context API for constexpr evaluation.

Important symbols/configuration: `Context` owns `ASTContext &Ctx`, shared `InterpStack Stk`, and cached `Program P`; provides evaluation entry points, type classification (`classify`, `canClassify`), function/block creation helpers, `shouldBeGloballyIndexed`, and `EvalID` tracking; `EvalIDScope` is a scoped increment/reset helper.

Dependencies: Exposes interfaces in terms of Clang AST (`Expr`, `VarDecl`, `FunctionDecl`, `BlockExpr`, `APValue`) and internal VM types (`Program`, `Function`, `Record`, `PrimType`).

Integration role: This is the main façade used by higher constexpr evaluation layers. Most other bytecode components depend on it for AST properties, type semantics, eval IDs, and program access.

Risks: `canClassify` is a policy boundary; callers that assume “classifiable” means “safe to treat as primitive” can mis-handle arrays/records/complex/vector types. Shared mutable stack and program state mean reentrancy must preserve invariants.

Study notes: Pair this with `Context.cpp`; the header tells you the stable API surface and which services the rest of the subsystem expects from context.

## `sources/llvm-project/clang/lib/AST/ByteCode/Descriptor.cpp`
Purpose: Implements `Descriptor`, the metadata object describing VM allocations, storage layout, nested fields/elements, and ctor/dtor behavior.

Important symbols/configuration: Helper families `ctorTy`/`dtorTy`, `ctorArrayTy`/`dtorArrayTy`, `ctorArrayDesc`/`dtorArrayDesc`, `ctorRecord`/`dtorRecord`, and `initField`/`initBase` populate inline descriptors and recursively initialize composite storage. Constructors cover primitives, primitive arrays, unknown-size arrays, composite arrays, records, and dummy descriptors. `needsRecordDtor`, `getType`, `getElemQualType`, `getDataType`, `hasTrivialDtor`, and `getElemDataSize` encode layout/type introspection.

Dependencies: Uses `Record`, `InlineDescriptor`, `InitMapPtr`, primitive wrappers (`Boolean`, `Floating`, `IntegralAP`, `Pointer`, `MemberPointer`, `FixedPoint`), and Clang AST nodes for source/type recovery.

Integration role: Every `Block` allocation is parameterized by a `Descriptor`; allocators, pointer logic, destruction, and diagnostics all consume these layout rules.

Risks: Layout logic is dense and depends on exact offset conventions, including inline descriptor placement immediately before nested objects. Union/base/virtual-base initialization semantics are subtle; mistakes here would corrupt lifetime or mutability tracking globally.

Study notes: Start with primitive vs primitive-array vs record constructors, then read `initField`/`initBase` to understand how per-field flags like `IsActive`, `IsConstInMutable`, and `LifeState` are seeded.

## `sources/llvm-project/clang/lib/AST/ByteCode/Descriptor.h`
Purpose: Declares storage descriptors, inline metadata formats, and block ctor/dtor callback types.

Important symbols/configuration: `BlockCtorFn` and `BlockDtorFn` define allocation-time and destruction-time hooks; `GlobalInlineDescriptor` tracks global initializer status; `Lifetime` enumerates object lifetime state; `InlineDescriptor` is embedded before composite subobjects and carries flags like `IsConst`, `IsInitialized`, `IsBase`, `IsVirtualBase`, `IsActive`, `InUnion`, `IsFieldMutable`, `IsConstInMutable`, `IsArrayElement`, and `IsVolatile`. `Descriptor` itself stores source origin, sizing, primitive/record/array identity, mutability flags, and ctor/dtor hooks.

Dependencies: Depends on `InitMap`, `PrimType`, Clang AST `Decl`/`Expr`, and `Record`.

Integration role: This is the canonical ABI/layout description used by blocks, pointers, evaluators, dynamic allocation, dumping, and diagnostics.

Risks: The distinction between metadata size, storage size, element size, and allocation size is critical. Unknown-size arrays use sentinel `UnknownSizeMark`, so callers must not blindly call `getSize()`. Many invariants are asserted rather than encoded in types.

Study notes: Learn `Descriptor`’s category predicates (`isPrimitive`, `isPrimitiveArray`, `isCompositeArray`, `isRecord`, `isUnion`) first; most subsystem control flow branches on them.

## `sources/llvm-project/clang/lib/AST/ByteCode/Disasm.cpp`
Purpose: Implements debug dumping/disassembly for functions, programs, descriptors, frames, records, blocks, and evaluation results.

Important symbols/configuration: `printArg<T>` decodes serialized opcode operands, with specializations for `Floating`, `IntegralAP`, and `FixedPoint`; `Function::dump` decodes bytecode using `Opcodes.inc`, pretty-prints instructions, and annotates jump arcs; `Program::dump` reports memory usage, globals, and functions; descriptor/block/frame dump helpers expose runtime metadata.

Dependencies: Uses `Opcode`, `Program`, `Function`, `InterpFrame`, `Descriptor`, `Pointer`, primitive wrappers, and LLVM formatting/color output utilities.

Integration role: Pure tooling/debug infrastructure. It is valuable for studying emitted bytecode and object layout without affecting interpreter semantics.

Risks: Debug code depends on serialized operand formats staying exactly aligned with opcode emission. If an opcode encoding changes without matching `GET_DISASM` logic, dumps become misleading rather than obviously failing.

Study notes: `Function::dump` is the best place to learn the bytecode stream format and how PC-relative jumps are encoded.

## `sources/llvm-project/clang/lib/AST/ByteCode/DynamicAllocator.cpp`
Purpose: Implements runtime heap allocation tracking for constexpr-evaluated `new`/`delete`-style operations.

Important symbols/configuration: `cleanup()` destroys all live allocations and nulls pointers as a final safety step; overloads of `allocate()` build array descriptors on demand for primitive or composite elements; `deallocate()` finds an allocation by source expression and block, invokes dtors, and either erases it or moves it to `DeadAllocations` if outstanding pointers still exist.

Dependencies: Uses `DynamicAllocator`’s descriptor pool, `Block`, `Descriptor`, `InterpState`, and source `Expr` identity as the allocation-site key.

Integration role: This is the dynamic-memory subsystem used by the interpreter when constexpr evaluation permits dynamic allocation tracking.

Risks: Allocation-site bookkeeping is keyed by `Expr *`, so semantic uniqueness depends on AST identity. Dead-but-still-pointed-to allocations are intentionally retained, meaning lifetime diagnostics rely on `DeadFlag` rather than actual release.

Study notes: The `Form` enum (`NonArray`, `Array`, `Operator`) matters because it influences initial `Lifetime` state of the top-level inline descriptor.

## `sources/llvm-project/clang/lib/AST/ByteCode/DynamicAllocator.h`
Purpose: Declares the dynamic allocation manager and its per-site bookkeeping structures.

Important symbols/configuration: `Form` encodes allocation shape; `Allocation` wraps owned raw memory and exposes `Block *`; `AllocationSite` groups all allocations produced by one source expression and tracks `NumAllocs` plus allocation form; `DescAllocator` is a `BumpPtrAllocator` for heap-created descriptors.

Dependencies: Builds on `Descriptor`, `InterpBlock`, LLVM containers, and `Expr` keys.

Integration role: Exposes the allocate/deallocate API consumed by the interpreter state and bytecode operations for `new`/`delete`.

Risks: Descriptor objects allocated from the bump allocator live until allocator teardown, so repeated dynamic array shapes can accumulate. The API assumes the caller passes the correct `Source`/`Block` pair on deallocation.

Study notes: Keep in mind there are two lifetimes here: descriptor lifetime via bump allocator, and block lifetime via per-allocation `unique_ptr`.

## `sources/llvm-project/clang/lib/AST/ByteCode/EvalEmitter.cpp`
Purpose: Implements the emitter that executes operations immediately instead of serializing bytecode, reusing `Compiler` lowering.

Important symbols/configuration: `interpretExpr`, `interpretDecl`, `interpretAsPointer`, `interpretAsLValuePointer`, and `interpretCall` are the main entry points; destructor destroys local blocks; `cleanup()` delegates to `InterpState`; label/jump APIs implement predicated execution via `CurrentLabel`/`ActiveLabel`; `createLocal` allocates a local `Block`; `emitRet<PT_Ptr>` contains complex return-value validation and lvalue-to-rvalue conversion logic; `updateGlobalTemporaries` synchronizes lifetime-extended temporaries back to cached `APValue`s.

Dependencies: Uses `Context`, `Program`, `InterpState`, `InterpStack`, `Block`, `Pointer`, `EvaluationResult`, opcode helpers from `Opcodes.inc`, and diagnostic helpers like `CheckFinalLoad`.

Integration role: This is the direct evaluator backend for AST walking. `Compiler<EvalEmitter>` emits into it during `Context::evaluate*` calls.

Risks: Return handling for pointers is subtle: it checks dynamic allocation escape, initialization state, past-end/string-literal cases, constness, and eval-ID ownership. Predicated execution means all emitters must respect `isActive()` or side effects leak across inactive branches.

Study notes: Read `emitRet<PT_Ptr>`, `speculate`, and local block management first; those are where evaluation-specific semantics diverge most from bytecode emission.

## `sources/llvm-project/clang/lib/AST/ByteCode/EvalEmitter.h`
Purpose: Declares the evaluation emitter interface used by `Compiler`.

Important symbols/configuration: Inherits `SourceMapper`; exposes label type aliases, `PtrCallback`, interpretation APIs, jump/speculation helpers, `createLocal`, source mapping override, parameter map `Params`, per-scope local descriptor lists `Descriptors`, and local storage vector `Locals`. Private state includes `InterpState S`, `EvaluationResult EvalResult`, conversion/initialization flags, pointer callback, current opcode token `OpPC`, and label bookkeeping.

Dependencies: Depends on `EvaluationResult`, `InterpState`, `Record`, `Source`, `Pointer`, and opcode prototypes generated from `Opcodes.inc`.

Integration role: This is the contract `Compiler<Emitter>` relies on when instantiated with `EvalEmitter`; virtual methods like `visitExpr`, `visit`, and `emitBool` are provided by the compiler template itself.

Risks: The class straddles emitted-opcode semantics and AST-driven control flow; bugs can come from mismatches between virtual hooks and opcode helpers. `Descriptors` and `Locals` must stay index-aligned with local offsets emitted by the compiler.

Study notes: The header is useful for understanding what the compiler expects from an emitter backend and what runtime state immediate evaluation keeps.

## `sources/llvm-project/clang/lib/AST/ByteCode/EvaluationResult.cpp`
Purpose: Implements validation of evaluation outputs, especially initialization completeness and dynamic-allocation escape checks.

Important symbols/configuration: `CheckFieldsInitialized` and `CheckArrayInitialized` recurse through records/arrays, skipping inactive union members and unnamed bitfields; `checkFullyInitialized` uses the originating decl/expr location for diagnostics; `collectBlocks` walks transitively reachable pointer-bearing storage; `checkReturnValue` rejects returning pointers/references into dynamic allocations and points diagnostics at the allocation site.

Dependencies: Uses `InterpState`, `Pointer`, `Descriptor`, `Record`, `Block`, and Clang diagnostics/source locations.

Integration role: `EvalEmitter` calls into this before finalizing results, so this file encodes important semantic checks beyond raw execution.

Risks: Pointer graph traversal deliberately ignores some cases (`!isUsefulPtr`), so safety depends on those filters matching language rules. Virtual bases are noted as TODO for full initialization checking.

Study notes: This file captures high-level constexpr validity rules more clearly than the low-level execution code; it is a good place to study semantic postconditions.

## `sources/llvm-project/clang/lib/AST/ByteCode/EvaluationResult.h`
Purpose: Declares the movable result wrapper for evaluation runs.

Important symbols/configuration: `ResultKind` has `Empty`, `Invalid`, and `Valid`; result stores `APValue Value`, optional source `DeclTy`, and debug-only `Context *Ctx`; private setters `setSource`, `takeValue`, `setInvalid`, `setValid` are friend-restricted to `EvalEmitter`/`InterpState`. Public API exposes `empty`, `isInvalid`, `toAPValue`, `stealAPValue`, `checkFullyInitialized`, `checkReturnValue`, and `getSourceType`.

Dependencies: Depends on Clang `APValue`, AST `Decl`/`Expr`, and internal `Pointer`, `Context`, `InterpState`, `SourceInfo`.

Integration role: It is the transport object returned from `EvalEmitter` interpretation APIs and consumed by `Context`.

Risks: `Kind == Valid` means “valid but empty,” while a non-empty actual value is represented by leaving `Kind` as `Empty` and storing `Value`; this is unusual and worth remembering when reading call sites.

Study notes: The friend-only mutation pattern explains why most validation occurs inside emitter logic instead of at API consumers.

## `sources/llvm-project/clang/lib/AST/ByteCode/FixedPoint.h`
Purpose: Defines the VM wrapper type for fixed-point values backed by `llvm::APFixedPoint`.

Important symbols/configuration: `FixedPoint` wraps `llvm::APFixedPoint` and exposes conversion helpers (`from`, `toSemantics`, `toFloat`, `toInt`, `toAPSInt`, `toAPValue`), classification/predicate helpers, serialization (`bytesToSerialize`, `serialize`, `deserialize`), comparison, and arithmetic ops (`add`, `sub`, `mul`, `div`, shifts). Several operations such as `rem`, bitwise ops, increment/decrement are stubbed or trivially return success/failure without real behavior.

Dependencies: Uses Clang `APValue` and comparison categories, LLVM `APFixedPoint`, `APInt`, `APSInt`, and float semantics.

Integration role: Serves as the primitive wrapper used by descriptors, opcode decoding, and arithmetic templates when `PrimType` is `PT_FixedPoint`.

Risks: Multiple operations are clearly incomplete placeholders; callers must ensure unsupported operations are never emitted or are handled elsewhere. `truncate()` currently returns `*this`, which is notable if real truncation semantics are expected.

Study notes: Treat this as partial support infrastructure; compare it against `Floating` and `IntegralAP` to see which capabilities are implemented vs deferred.

## `sources/llvm-project/clang/lib/AST/ByteCode/Floating.cpp`
Purpose: Provides minimal out-of-line helpers for `Floating`.

Important symbols/configuration: Defines `operator<<` by delegating to `print`, and `getSwappedBytes` as a no-op identity function.

Dependencies: Only depends on `Floating.h`.

Integration role: Mostly linkage cleanup and debug/utility support.

Risks: `getSwappedBytes` being identity implies byte-swapping/endian transformations are either unsupported or unnecessary in current usage.

Study notes: Real logic lives in `Floating.h`; this file is not semantically significant.

## `sources/llvm-project/clang/lib/AST/ByteCode/Floating.h`
Purpose: Defines the VM floating-point wrapper with compact in-place or external-memory storage.

Important symbols/configuration: `ALLOCATE_ALL` debug macro can force heap-backed storage for all floats; `Floating` stores either a single-word `Val` or `uint64_t *Memory` plus APFloat semantics enum. Provides conversions, comparison, classification, printing, serialization/deserialization, memory bitcasting, and arithmetic (`add`, `sub`, `mul`, `div`, `increment`, `decrement`, `neg`). `singleWord()` optimizes small formats into inline storage.

Dependencies: Uses `Primitives.h`, Clang `APValue`, LLVM `APFloat`/`APInt`, and floating semantics helpers.

Integration role: This is the runtime representation for `PT_Float`, used by descriptors, opcode streams, and evaluators.

Risks: Ownership is external when constructed from a memory buffer; misuse can alias or outlive storage. Serialization layout depends on storing raw `Semantics` enum bytes, so compatibility is tightly coupled to LLVM internals.

Study notes: The split between inline and external storage is a recurring pattern across variable-width numeric wrappers in this subsystem.

## `sources/llvm-project/clang/lib/AST/ByteCode/Frame.h`
Purpose: Declares a small abstract base class for stack frames shared by interpreter and AST walker paths.

Important symbols/configuration: Pure virtual APIs `describe`, `getCaller`, `getCallRange`, and `getCallee`.

Dependencies: Uses `SourceLocation`/`SourceRange`, `FunctionDecl`, and LLVM raw streams.

Integration role: Provides a common diagnostic/introspection interface independent of concrete frame implementation.

Risks: Minimal; correctness depends on concrete subclasses honoring lifetime and caller-chain semantics.

Study notes: This is a thin abstraction layer; the substantive implementation is elsewhere (`InterpFrame`).

## `sources/llvm-project/clang/lib/AST/ByteCode/Function.cpp`
Purpose: Implements construction and source-location lookup for bytecode `Function` objects.

Important symbols/configuration: Constructor classifies function kind (`Ctor`, `CopyOrMoveCtor`, `Dtor`, `LambdaStaticInvoker`, `LambdaCallOperator`, `CopyOrMoveOperator`, `Normal`) and captures flags such as `Variadic`, `Immediate`, `Constexpr`, and `Virtual`. `getSource(CodePtr)` maps bytecode PC offsets through `SrcMap` using `lower_bound`.

Dependencies: Uses `Program`, Clang AST declarations, and lambda helpers.

Integration role: Populates the semantic metadata attached to emitted bytecode bodies; downstream interpreter/debug code consults these flags to enforce calling conventions and special behavior.

Risks: `getSource` assumes `SrcMap` is non-empty when `hasBody()` is true; malformed source maps would give misleading diagnostics.

Study notes: The function-kind classification here is small but central for understanding special cases elsewhere, especially constructors/destructors and lambda invokers.

## `sources/llvm-project/clang/lib/AST/ByteCode/Function.h`
Purpose: Declares bytecode functions and lexical/local scope metadata.

Important symbols/configuration: `Scope` stores per-block `Local` descriptors used for cleanup; `FunctionDeclTy` is `FunctionDecl*` or `BlockExpr*`; `Function::ParamDescriptor` carries descriptor, stack offset, frame offset, and `PrimType`. `Function` stores frame size, argument size, bytecode buffer, source map, scopes, params, and many semantic flags (`HasThisPointer`, `HasRVO`, `HasBody`, `Defined`, `Variadic`, `Virtual`, `Immediate`, `Constexpr`). Calling convention is documented explicitly: optional RVO pointer, optional `this`, then written params.

Dependencies: Uses `Descriptor`, `Source`, Clang AST decls/attrs, and LLVM containers.

Integration role: Central compiled artifact produced by bytecode emission and consumed by interpreter execution, debug dumping, and context caching.

Risks: The distinction between written parameters and full call-time parameters is subtle and affects stack layout everywhere. Comments note `ParamDescriptors` include both RVO and instance pointer conceptually, but storage here only holds written params plus flags, so callers must reconstruct full convention carefully.

Study notes: The documented calling convention in this header is one of the best entry points for understanding frame layout across the subsystem.

## `sources/llvm-project/clang/lib/AST/ByteCode/InitMap.cpp`
Purpose: Implements bitset-based tracking for primitive-array element initialization and lifetime.

Important symbols/configuration: `initializeElement` sets initialization bits and decrements `UninitFields`; `isElementInitialized` fast-paths when all initialized; `startElementLifetime` and `endElementLifetime` manipulate the second half of the bitmap, where bits are inverted so `0` means alive.

Dependencies: Uses `InitMap` definitions only.

Integration role: Primitive arrays use `InitMapPtr` instead of per-element inline descriptors, so this file underpins initialization/lifetime checks for those arrays.

Risks: The dual-use bitmap with inverted lifetime bits is compact but non-obvious; bugs here can silently invert liveness semantics.

Study notes: Read together with `InitMap.h` comments; otherwise the bucket and index math is easy to misread.

## `sources/llvm-project/clang/lib/AST/ByteCode/InitMap.h`
Purpose: Declares the compact initialization/lifetime bitmap for primitive arrays and its pointer-sized wrapper.

Important symbols/configuration: `InitMap` stores `NumElems`, `UninitFields`, `DeadFields`, and heap-owned `uint64_t[] Data`; `numFields(N)` allocates space for both initialization and lifetime bitsets. `InitMapPtr` uses tagged pointer values: `0` for no map, `1` for “all initialized,” otherwise an actual `InitMap *`.

Dependencies: Standard library only.

Integration role: Used inside array descriptors/storage to avoid per-element descriptors for primitive arrays while still tracking partial initialization and lifetime.

Risks: Tagged-pointer encoding assumes aligned heap pointers never collide with sentinel `1`. Wrapper semantics mean “no init map” and “all initialized” are distinct states.

Study notes: This is a compact optimization layer; understand it before interpreting primitive-array checks in `Pointer`/`EvaluationResult` code.

## `sources/llvm-project/clang/lib/AST/ByteCode/Integral.h`
Purpose: Defines fixed-width integral wrapper types for common machine-sized integer primitives and several address-like integral kinds.

Important symbols/configuration: `Integral<Bits,Signed>` stores either numeric `ReprT`, pointer-plus-offset, or address-label-difference, distinguished by `IntegralKind`; supports APValue conversion for address-like forms, arithmetic/bitwise ops, truncation, shifts, comparisons, count-leading-zeros, and memory bitcasting. `Repr` specializations map bit widths to C++ host types.

Dependencies: Uses Clang `APValue`, `CharUnits`, comparison categories, `Descriptor`, `InterpBlock`, `Primitives.h`, LLVM `APInt`/`APSInt`, and `AddrLabelExpr`.

Integration role: Represents most fixed-size integer `PrimType`s efficiently and also carries encoded addresses used in constant-evaluation semantics.

Risks: Only widths >= 16 are allowed here; 8-bit forms appear handled elsewhere. The union-based representation relies on `IntegralKind` discipline; numeric-only methods assert `isNumber()`. Some operations do not check UB beyond helper calls like `CheckAddUB`.

Study notes: The address-like cases explain why “integral” VM values can sometimes convert to lvalue APValues instead of plain integers.

## `sources/llvm-project/clang/lib/AST/ByteCode/IntegralAP.h`
Purpose: Defines arbitrary-precision integer wrappers used when primitive widths exceed built-in host sizes.

Important symbols/configuration: `IntegralAP<Signed>` stores either one word inline or an external `uint64_t *Memory`, plus `BitWidth`; supports conversion, comparison, arithmetic, shifts, serialization, memory bitcasting, sign-aware truncation, and APValue generation. `CheckAddSubMulUB` handles signed overflow detection by widening/truncating via `APSInt`.

Dependencies: Uses Clang `APValue`, comparison categories, LLVM `APInt`/`APSInt`, and `Primitives.h`.

Integration role: Backs `PT_IntAP` and `PT_IntAPS`, complementing `Integral` for non-native-width integers.

Risks: Like `Floating`, ownership is external when memory-backed. `deserialize` expects `Result->BitWidth` to already be set, so callers must initialize shape before loading bytes.

Study notes: Compare with `Floating`: both use “inline if single word, else external memory” storage, but `IntegralAP` puts more responsibility on callers during deserialization.
