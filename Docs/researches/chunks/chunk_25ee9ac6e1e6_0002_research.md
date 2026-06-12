# Chunk Research: chunk_25ee9ac6e1e6_0002

Source: `sources/llvm-project/flang/lib/Lower/ConvertExpr.cpp`
Line range: 5786-7755

## Scope

This chunk covers the end of `ArrayExprLowering` and the public lowering entry points that follow it. It starts in the middle of the `ArrayExprLowering::genarr(const ExtValue &, ComponentPath &, mlir::Value)` base array-reference routine, continues through optional elemental argument handling, array constructor lowering, logical/relational array expression lowering, explicit-iteration-space data-reference path lowering, `ArrayExprLowering` state accessors, and then exits the anonymous namespace into `Fortran::lower::*` wrappers for scalar expressions, array assignments, boxing, subroutine calls, explicit iteration-space array loads/stores, and Cray pointer address conversion.

The chunk is not standalone: earlier lines define `ArrayExprLowering`, `ComponentPath`, `IterationSpace`, `ConstituentSemantics`, `genMasks`, `lowerArrayExpression`, assignment drivers, scalar lowering helpers, character/derived array amend helpers, vector-subscript helpers, and the first half of `genarr(const ExtValue &, ComponentPath &, mlir::Value)`.

## APIs and Entry Points

In-chunk methods on `ArrayExprLowering` include:

- `genarr(const ExtValue &, ComponentPath &, mlir::Value CrayPtr = nullptr)`: lowers an array storage value plus component/slice path into a continuation `CC` producing element values, element addresses, boxed arrays, or update continuations depending on `semant`.
- `genOptionalArrayFetch(const SomeExpr &)`: prepares an optional array actual for elemental procedure/intrinsic calls, returning an element-fetch continuation, an `isPresent` test, and the element type.
- `genarrForwardOptionalArgumentToCall(const SomeExpr &)`: handles scalar or array optional actuals for elemental calls by producing a continuation that yields the actual element or a zero value when absent.
- `reduceRank(mlir::Type, mlir::Value)`: computes a boxed sequence type after invariant dimensions in a `fir.slice` reduce rank.
- `genarr` overloads for `ComplexPart`, `Substring`, `FunctionRef`, `ArrayConstructor`, logical operators, relational operators, `Designator`, `Symbol`, `Component`, `ArrayRef`, `CoarrayRef`, `NamedEntity`, and `DataRef`.
- Array constructor helpers: `computeElementSize`, `memcpyType`, `createCallMemcpy`, `growBuffer`, `copyNextArrayCtorSection`, and `genArrayCtorInitializer` overloads.
- Explicit-iteration data-reference helpers: `ranked`, `extendComponent`, `lowerPath`, `genSubstringBounds`, `applyPathToArrayLoad`, `genImplicitArrayAccess`, `genAsScalar`, and pointer-assignment tail checks.
- State/semantic accessors: constructors, `getLoc`, `isCopyInCopyOut`, `isProjectedCopyInCopyOut`, `isCustomCopyInCopyOut`, `isLeftHandSide`, `isBoxValue`, `isReferentiallyOpaque`, `isValueAttribute`, `nextPathSemantics`, `isUnordered`, `setUnordered`, pointer-assignment bounds helpers, and `setLoweredProcRef`.

Public or namespace-scope APIs after the class include:

- `createSomeExtendedExpression`, `createSomeInitializerExpression`, `createSomeExtendedAddress`, and `createInitializerAddress`.
- Three overloads of `createSomeArrayAssignment`.
- `createAnyMaskedArrayAssignment`, `createAllocatableArrayAssignment`, and `createArrayOfPointerAssignment`.
- `createSomeArrayTempValue`, `createLazyArrayTempValue`, and `createSomeArrayBox`.
- `createMutableBox`.
- `isParentComponent`, `updateBoxForParentComponent`, and `createBoxValue`.
- `createSubroutineCall`.
- `genArrayLoad` template plus `ArrayRef` specialization.
- `createArrayLoads`, `createArrayMergeStores`, and `addCrayPointerInst`.

## Control Flow

The opening region completes array section lowering. It builds or reuses a `fir.slice`, adjusts substring bounds to zero-based offset plus nonnegative size, applies component path types through `fir::applyPathToType`, records the array operand/shape, and then branches by constituent semantics.

For `BoxValue`, it reduces rank through `reduceRank`, chooses `fir.box` or `fir.class` when applicable, adjusts character substring LEN to unknown length, preserves non-default lower bounds and nondeferred LEN params when there is no slice, and emits either `fir.rebox` or `fir.embox`. The returned continuation simply forwards a `fir::BoxValue`.

For `RefOpaque`, it returns a continuation that converts loop indices with `fir::factory::originateIndices`, emits `fir.array_coor`, and wraps character substrings using `genLenOfCharacter` and `CharacterExprHelper::createSubstring`. This path intentionally avoids copy-in/copy-out.

For ordinary array values, it creates `fir.array_load` from the base memref, or from the loaded Cray pointee address if `CrayPtr` is provided. From there:

- Projected copy-in/copy-out stores `destination = arrLoad` and returns either `ccStoreToDest` or `defaultStoreToDestination`.
- Custom copy-in/copy-out emits `fir.array_modify` inside the continuation and returns an abstract array extended value.
- Copy-in/copy-out returns the loaded array value.
- VALUE attribute fetches/accesses an element, stores it into an adapted temporary, and returns that temp as the element extended value.
- The default path emits `fir.array_access` for adjusted element types, with character substring handling, or `fir.array_fetch` for plain scalar elements.

Optional elemental argument lowering first evaluates inquiry/presence state outside the element loop. Optional boxed assumed-shape/polymorphic arrays may be transformed with `absentBoxToUnallocatedBox`; mutable boxes are read. The `fir.array_load` is marked with the optional attribute so later passes know its shape is unsafe to use unconditionally. Array optional operands are pushed as `mayBeAbsent` fallback shapes. The forward-to-call wrapper returns a scalar optional value directly for rank zero, and for arrays emits an element-level `fir.if` that yields either the fetched element or a zero value.

Array constructors are lowered to an incremental heap-buffer pattern. `genarr(ArrayConstructor)` allocates or defers a buffer, tracks current position and capacity in temporaries, visits each ac-value, lowers scalar elements or nested array values, computes element size, copies sections into the buffer, grows the buffer as needed, records character length from the first character element, attaches a cleanup `fir.freemem`, then returns a continuation over the constructed `ArrayBoxValue` or `CharArrayBoxValue`. `ImpliedDo` initializers emit a `fir.do_loop`, push an implied-do binding into `symMap`, thread the buffer through the loop-carried argument, finalize per-loop `StatementContext` scopes, and return a non-copy result for the loop-produced buffer.

Logical and relational array operations are elemental continuations. Boolean logical operations convert operands to `i1` and emit `arith` boolean/comparison ops. Numeric/complex/character relations delegate to signed/unsigned/floating predicate translators, `fir::CmpcOp`, or runtime character compare. Designators and data refs route through `ComponentPath` to either implicit access or explicit-space loaded-array access.

Explicit iteration-space data references use pre-existing `fir.array_load` bindings from `ExplicitIterSpace`. `lowerPath` walks the reversed path, building prefix/suffix component lists, slice indices, scalar subscript offsets, field indices, and optional coordinate-extension functions for boxed pointer/allocatable components. `applyPathToArrayLoad` lowers the final access/update behavior against the existing load and its loop-carried value: projected assignments use `fir.array_update` or `fir.array_amend`; custom assignments use `fir.array_modify`; transparent/opaque reads use `fir.array_access` or `fir.array_fetch`; pointer assignment may embox a regular RHS element into a pointer box.

After `ArrayExprLowering`, the public wrappers mostly dispatch into `ScalarExprLowering` or `ArrayExprLowering` static drivers. `createSubroutineCall` has the most control flow: user-defined assignment is split into elemental array assignment, scalar defined assignment inside FORALL, unsupported non-elemental FORALL array assignment, or ordinary scalar-expression lowering outside WHERE/FORALL. Non-assignment subroutine calls assert there is no active WHERE/FORALL context, route elemental calls with array args to `lowerElementalSubroutine`, otherwise lower as a normal expression and return the base value.

Explicit iteration-space support at the end emits `fir.array_load` operations before a loop nest with `createArrayLoads`, binds them into `ExplicitIterSpace`, and later emits `fir.array_merge_store` after the outer loop with `createArrayMergeStores`, then clears/reset loop state and advances the explicit-space counter.

## State and Data

Key mutable `ArrayExprLowering` fields visible here are:

- `ccStoreToDest`, `ccPrelude`, and `ccLoadDest`, which customize assignment lowering around generated continuations.
- `destination`, set to the active `fir.array_load` for merge/update cases.
- `destShape`, seeded from the first array operand or destination and adjusted by slices, vector subscripts, and transpose logic from earlier code.
- `arrayOperands`, appended for ordinary and optional array operands to induce implicit iteration space shape.
- `explicitSpace` and `implicitSpace`, normalized to non-null only when active/non-empty by the constructor.
- `semant` and one-shot `nextPathSemant`, which control whether arrays lower as values, references, boxes, VALUE temporaries, or update targets.
- `lbounds` and `ubounds`, which encode pointer-assignment bounds-spec/remap state and alter RHS/LHS boxed-pointer handling.
- `unordered`, which records whether generated loops may be unordered.
- `loweredProcRef`, used by earlier elemental context code to recover call iteration shape.

Array constructor state is stored in generated FIR temporaries, not C++ fields: `.buff.size`, `.buff.pos`, heap `mem`, optional `charLen`, and loop-carried buffer values in implied-do loops. Buffer growth doubles to `2 * needed`, updates `buffSize`, calls the FIR realloc helper, and returns the new memory through `fir.if`.

Path state is accumulated in `ComponentPath`: `reversePath`, `prefixComponents`, `suffixComponents`, `trips`, `substring`, `pc` iteration-space mapper, `extendCoorRef`, and `applied`. This chunk mutates those fields heavily and resets parts of them after path application.

## Dependencies

This chunk depends on Flang lowering infrastructure:

- FIR/HLFIR builder operations and types: `fir::FirOpBuilder`, `fir::ArrayLoadOp`, `ArrayFetchOp`, `ArrayAccessOp`, `ArrayUpdateOp`, `ArrayModifyOp`, `ArrayAmendOp`, `ArrayMergeStoreOp`, `SliceOp`, `EmboxOp`, `ReboxOp`, `BoxAddrOp`, `CoordinateOp`, `AllocaOp`, `AllocMemOp`, `FreeMemOp`, `IfOp`, `DoLoopOp`, `FieldIndexOp`, `LoadOp`, `StoreOp`, `AbsentOp`, and FIR box/sequence/character/record/pointer/class types.
- MLIR arithmetic/control support: `arith::SubIOp`, `AddIOp`, `MulIOp`, `CmpIOp`, `SelectOp`, `XOrIOp`, `AndIOp`, `OrIOp`, `CmpFOp`, `LLVM::MemcpyOp`, `func::FuncOp`, and function types.
- Fortran evaluate/semantics APIs: `SomeExpr`, `Expr`, `Designator`, `FunctionRef`, `ProcedureRef`, `ArrayConstructor`, `ImpliedDo`, `ArrayRef`, `Component`, `DataRef`, `NamedEntity`, `ComplexPart`, `Substring`, `Relational`, `LogicalOperation`, `IsVariable`, `HasVectorSubscript`, `IsAllocatableOrPointerObject`, `MayBePassedAsAbsentOptional`, `GetLastSymbol`, `IsPointer`, `IsPureProcedure`, and parent component flags.
- Lowering helpers defined earlier or elsewhere: `ScalarExprLowering`, `translateSomeExprToFIRType`, `lowerNewArrayExpression`, assignment lowering static methods, `asScalar`, `asScalarRef`, `asScalarArray`, `asInquired`, `genActualIsPresentTest`, `genOptionalValue`, `absentBoxToUnallocatedBox`, `arrayLoadExtValue`, `convertElementForUpdate`, `defaultStoreToDestination`, `populateBounds`, `getShape`, `isArray`, `isElementalProcWithArrayArgs`, intrinsic lowering utilities, caller interface utilities, and character/record assignment factories.
- Runtime/factory support: realloc discovery, memcpy argument creation, character compare/copy/substring helpers, lower-bound/extent readers, non-default lower-bound and nondeferred LEN extraction, record assignment, and zero-value creation.

## Risks and Edge Cases

- The chunk starts mid-function after substring lower-bound conversion; correctness of the first lines depends on earlier code ensuring `substringBounds` is nonempty and type-compatible.
- Several cases remain `TODO` or fatal: dynamic non-character sized constructor elements, PDT size/offset, deep copy for records with allocatable members, unhandled constructor extended values, type/descriptor inquiry in array expressions, structure constructors, coarray references, procedure designators, parenthesized arguments in elemental calls, nontrivial optional elemental user-defined procedures, non-elemental user-defined array assignment inside FORALL, array-as-element assignment, and pointer/allocatable component part-ref assignments in some FORALL contexts.
- `reduceRank` infers rank from slice triples and treats `undef` middle operands as invariant dimensions; incorrect slice encoding from earlier chunks would silently change boxed rank.
- Character substring handling is split across box, opaque reference, default access, and projected update paths. LEN/offset bugs are possible because some paths use unknown LEN boxes while others compute `genLenOfCharacter` from the load or sequence type.
- Optional array handling intentionally creates array loads whose shape may be undefined when absent; safety relies on the optional attribute and on consumers only using those shapes conditionally or as fallback.
- Array constructor copying uses raw `llvm.memcpy` for array sections and character values backed by address storage. This depends on correct element byte-size computation, volatility propagation, and the assumption that shallow copying is acceptable except for the explicitly rejected allocatable-member records.
- `genArrayCtorInitializer(ImpliedDo)` records the first character length in a temporary allocated inside the loop body scope, then loads it after the loop. That pattern assumes the temporary lifetime and initialization are valid for all non-empty character constructor cases.
- Explicit-space `lowerPath` has explicit FIXME/TODO notes for non-1 lower bounds on components and type parameter threading. Scalar component subscripts after the base often subtract constant one instead of a real component lower bound.
- `applyPathToArrayLoad` mutates captured `components` in lambdas, including `resetExtendCoorRef`; repeated invocation assumptions are subtle because continuations may be copied and evaluated in generated loop contexts.
- Pointer assignment paths depend on `lbounds` presence only; bounds-spec versus bounds-remap details are used elsewhere. The RHS emboxing path notes that type parameters from the load may not match the final subobject.
- `createBoxValue` avoids `createSomeArrayBox` when vector subscripts are present, falling back to extended address plus `createBox`; vector-subscript boxing semantics therefore depend on scalar/address lowering outside this chunk.
- `createSubroutineCall` asserts subroutine calls are not allowed inside active WHERE/FORALL unless user-defined assignment handling is selected; callers must enforce that routing before invoking this API.
- `addCrayPointerInst` constructs an embox/box_addr/conversion sequence based on pointer and pointee types; invalid or unexpected Cray pointer FIR types could produce bad pointer-to-pointer conversions.

## Unresolved Cross-Chunk References

- The beginning of `genarr(const ExtValue &, ComponentPath &, mlir::Value)` is outside this chunk, including setup for substring bounds, `ComponentPath::isSlice`, `builder.createSlice`, and the exact conditions that reach line 5786.
- The definitions of `ArrayExprLowering` type aliases, `CC`, `IterSpace`, `ArrayOperand`, `ComponentPath`, and many core methods such as `lowerArrayAssignment`, `lowerNewArrayExpression`, `lowerArrayExpression`, `genMasks`, and `defaultStoreToDestination` are outside this chunk.
- Scalar expression lowering (`ScalarExprLowering`) is defined before this chunk and is heavily reused by public wrappers and `genArrayLoad`.
- Helper functions for character/derived array amend and abstract array extended-value conversion are defined before this chunk.
- Intrinsic/procedure call lowering paths that feed `genarr(FunctionRef)` and `createSubroutineCall` rely on earlier code for `genProcRef`, elemental argument preparation, and caller interface behavior.
- The public declarations for the `Fortran::lower::*` functions are outside this source slice, likely in lowering headers consumed by bridge/statement lowering code.
- The final per-file behavior requires earlier chunks to explain how implicit loop nests are created, how `arrayOperands` and `destShape` are consumed, and how merge-store cleanup is coordinated around this tail code.
