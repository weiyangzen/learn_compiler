# Chunk Research: chunk_ff48fbc0d6fe_0001

Source path: `sources/llvm-project/flang/lib/Lower/ConvertExpr.cpp`  
Line range: 1-5785

## Scope Note

This chunk covers the top of Flang's expression lowering implementation through the beginning of `ArrayExprLowering::genarr(const ExtValue &, ComponentPath &, mlir::Value)`. The range ends mid-function at line 5785, so later array-reference completion, public wrapper functions, and final class state definitions are cross-chunk dependencies rather than fully visible here.

## Purpose and Major APIs

The file implements lowering from `Fortran::evaluate::Expr` and related semantic nodes to FIR/MLIR values. This chunk defines the main scalar-expression lowering engine and the first large part of the array-expression lowering engine.

Visible command-line controls:

- `generateArrayCoordinate`: switches scalar array element lowering from `fir.coordinate_of` to `fir.array_coor`.
- `clInitialBufferSize`: declared for array constructor buffering, but use is outside this chunk.
- `optimizeTranspose`: enables inline `TRANSPOSE` lowering when converter options also allow it.
- `inlineCopyInOutForBoxes`: chooses inline copy loops versus runtime assignment helpers for descriptor-based copy-in/copy-out.

Visible top-level helpers include:

- Relational predicate translators: `translateSignedRelational`, `translateUnsignedRelational`, and `translateFloatRelational`.
- Optional argument helpers: `genActualIsPresentTest`, `genOptionalValue`, `genOptionalAddr`, `genOptionalBox`, and `absentBoxToUnallocatedBox`.
- Extended-value helpers: `arrayLoadExtValue`, `placeScalarValueInMemory`, `createInMemoryScalarCopy`, `genLoad`, `createBoxProcCharTuple`, and transpose-detection helpers.
- Array update helpers: `genScalarUserDefinedAssignmentCall`, `arrayModifyToExv`, `createDerivedArrayAmend`, `createCharArrayAmend`, and `convertToArrayBoxValue`.

The main visible classes are:

- `ScalarExprLowering`: lowers scalar expressions, scalar designators, procedure references, structure constructors, scalar loads, scalar arithmetic, scalar intrinsics, and call arguments.
- `ArrayExprLowering`: lowers array assignments, masked assignments, allocatable array assignment, lazy array temporaries, elemental assignments/subroutines/procedure calls, array expression loops, masks, slices, vector subscripts, and elemental scalar operations.

## Scalar Lowering Control Flow

`ScalarExprLowering` is a visitor-style class around `gen`, `genval`, and `genref` overloads. `gen` generally returns an address-like `fir::ExtendedValue`, `genval` returns a value-like result, and `genref` ensures a scalar non-reference expression can be materialized into temporary memory when an address is needed.

Scalar designator flow:

- Symbol references are retrieved from `AbstractConverter::getSymbolExtendedValue`.
- Mutable boxes are read when normal value/address semantics do not need mutable box identity.
- Function result symbols may be converted to their actual result storage type for multiple-entry functions.
- Cray pointees are lowered through `Fortran::lower::addCrayPointerInst`.
- Components are linearized by `reverseComponents`, field-indexed with `fir::FieldIndexOp`, then converted to an `ExtendedValue` with FIR factory helpers.
- Array elements use either `fir.coordinate_of` or `fir.array_coor` depending on `generateArrayCoordinate`.
- Coarray references delegate to `CoarrayExprHelper`.

Scalar value flow:

- Arithmetic, negation, power, complex construction, relational comparisons, logical operations, character concatenation, and MIN/MAX-style extrema map to MLIR arithmetic, FIR complex helpers, runtime character comparison, or FIR helper calls.
- Character scalar values carry length through `CharBoxValue`; substring lowering uses `CharacterExprHelper::createSubstring`.
- Parentheses insert `fir.no_reassoc`.
- Constants delegate to `Fortran::lower::convertConstant`, with initializer handling for derived constants.
- Structure constructors allocate a temporary record, initialize it through runtime derived-type initialization, and assign each constructor component with scalar assignment, array assignment, pointer association, or TODO/error paths for unsupported component kinds.

Procedure call flow:

- Intrinsics and intrinsic module procedures dispatch through `genIntrinsicRef`, using `fir::getIntrinsicArgumentLowering`, `prepareCustomIntrinsicArgument`, and `lowerCustomIntrinsic` when optional handling is custom.
- Statement functions are handled by pushing a symbol-map scope, binding dummy arguments to actual expressions, binding needed host-associated symbols, lowering the statement expression, then popping the scope.
- Non-elemental calls use `CallerInterface` and `genRawProcedureRef`.
- Actual arguments are lowered according to `PassEntityBy`: value, base address, box char, mutable box, box, address-and-length, char-procedure tuple, and value-attribute variants.
- `prepareActualToBaseAddressLike`, `genCopyIn`, and `genCopyOut` implement copies for VALUE arguments, non-contiguous arrays, optional arguments that may be absent, and descriptor-based runtime copy-in/copy-out.
- Pointers and allocatables modified by calls are tracked and synchronized back with `syncMutableBoxFromIRBox`.

## Array Lowering Control Flow

`ArrayExprLowering` uses continuations (`CC`) that accept an `IterationSpace` and produce an `ExtendedValue` for one element or one array update. It drives FIR array SSA operations such as `fir.array_load`, `fir.array_fetch`, `fir.array_update`, `fir.array_modify`, `fir.array_amend`, and `fir.array_merge_store`.

Public/static entry points visible in this chunk include:

- `lowerArrayAssignment`: sets projected copy-in/copy-out semantics for the LHS, computes destination shape, lowers the RHS as ref-transparent, then either finalizes an explicit iteration space or emits `fir.array_merge_store`.
- `lowerAnyMaskedArrayAssignment`: dispatches scalar FORALL assignment versus array assignment when explicit and/or implicit mask spaces are active.
- `lowerArrayOfPointerAssignment`: records pointer-assignment bounds and lowers scalar pointer assignment in explicit iteration spaces; ranked RHS auto-boxing is TODO.
- `lowerAllocatableArrayAssignment`: lowers RHS first to get shape, reallocates the mutable box with `genReallocIfNeeded`, then lowers assignment into each possible new LHS storage branch.
- `lowerBoxedArrayExpression`: requires the resulting array expression to lower to a box-like value.
- `lowerNewArrayExpression`: creates a temporary array expression result, merges the computed value into the temp, and returns an `ArrayBoxValue`/`CharArrayBoxValue`.
- `lowerLazyArrayExpression`: creates ragged/lazy array storage and stores each element through a custom destination continuation.
- `lowerElementalUserAssignment`, `lowerElementalSubroutine`, and `lowerScalarUserAssignment`: lower elemental user assignment/subroutine semantics in explicit iteration contexts.

Loop construction:

- `genIterationShape` chooses shape from precomputed destination shape, destination `array_load`, array operands, or an elemental passed object.
- `genIterSpace` allocates a destination temp if needed, runs an optional prelude, creates implicit loops with `genImplicitLoops`, and nests WHERE mask conditionals inside the innermost loop.
- `genImplicitLoops` builds `fir.do_loop` nests from extent values, using `extent - 1` closed upper bounds and preserving an array SSA inner argument when updating an array.
- `lowerArrayExpression(CC, Type)` runs the element continuation, stores or amends the destination with `ccStoreToDest` or `defaultStoreToDestination`, finalizes element-local cleanup, emits `fir.result`, and returns the outer array result as an abstract array extended value.

Mask handling:

- `genMasks` evaluates WHERE mask expressions before assignment side effects.
- For explicit spaces with lazily allocated masks, `prepareRaggedArrays` walks the explicit loop stack, allocates header/data levels via runtime ragged-array helpers, and rebinds mask closures.
- `genMaskAccess` returns a continuation that maps iteration indices through `originateIndices`, reads a mask element with `fir.array_coor`, and converts it to `i1`.

Elemental call handling:

- `genElementalArgument` adjusts constituent semantics for by-reference, data-address, and by-value elemental arguments, materializing non-variable elements in memory when required.
- `genElementalIntrinsicProcRef` pre-lowers elemental intrinsic arguments into continuations and delegates each element call to intrinsic lowering. Custom optional intrinsic handling carries both element continuations and presence tests.
- `genElementalUserDefinedProcRef` builds a `CallerInterface`, creates one continuation per actual argument, handles pass-by modes, enforces ordered loops for impure or modifying elemental procedures, and emits one call per element.
- `genTransposeProcRef` optimizes `TRANSPOSE` by swapping 2D destination/iteration shape and indexing the argument with reversed iteration values.
- `genProcRef` chooses inline transpose, elemental intrinsic/user-defined calls, scalar transformational calls inside explicit spaces, or hoisted non-elemental calls whose result is then indexed as an array.

Array expression operators:

- Scalar/typeless expressions can be forwarded as invariant continuations.
- Elementwise conversions, complex parts, parentheses, integer/real/complex negation, binary arithmetic, division, power, extrema, complex construction, character concatenation, length-setting, and constants are implemented as continuations over `IterationSpace`.
- Vector subscript support starts here: conversions around vector subscripts are ignored for fetching, vector subscript symbols can be extracted, vector extents can update `destShape`, and vector elements are fetched with a one-dimensional projected iteration space.
- Slice index construction starts in `genSliceIndices`, building triplets, destination shape entries, and projection continuations for triplets, vector subscripts, and scalar subscripts.

## State and Invariants

`ConstituentSemantics` is central. It distinguishes scalar value/address/box modes and array modes such as `RefTransparent`, `ByValueArg`, `CopyInCopyOut`, `ProjectedCopyInCopyOut`, `CustomCopyInCopyOut`, and `RefOpaque`. `PushSemantics` temporarily changes this mode with RAII.

Important visible `ArrayExprLowering` state includes:

- `semant`: current constituent-lowering semantics.
- `explicitSpace` and `implicitSpace`: FORALL and WHERE contexts.
- `ccStoreToDest`, `ccLoadDest`, and `ccPrelude`: optional continuations overriding destination creation, element storage, and pre-loop allocation.
- `destination`: active `fir::ArrayLoadOp` representing the array SSA destination.
- `destShape`: explicit or inferred iteration extents.
- `arrayOperands`: array bases/shapes/slices collected while lowering operands.
- `elementCtx`: whether element-local temporary cleanup scope is active.
- `loweredProcRef`: procedure-ref context used for shape inference.
- Pointer assignment state is partially visible through `setPointerAssignmentBounds`, `lbounds`, `ubounds`, and `isPointerAssignment` references; the backing members and some helpers are defined later.

Key invariants and assumptions:

- Scalar compare lowering expects unboxed scalar operands; arrays are expected to be handled by array lowering.
- `arrayLoadExtValue` rejects sliced `fir.array_load` and has TODO paths for components requiring dereference/type-parameter recovery.
- Many assignment paths require destination shape to be known before loop construction.
- Derived and character array elements are treated as memory references; trivial numeric/logical elements are assigned by value.
- Elemental user procedures that may modify arguments or are impure force ordered loops.
- Optional descriptor reads must be guarded or converted to safe unallocated boxes before unconditional inquiry.
- Parenthesized variables passed as arguments may require copies to avoid argument association with original storage.

## Dependencies

This chunk depends heavily on Flang lowering and FIR infrastructure:

- Lowering APIs: `AbstractConverter`, `SymMap`, `StatementContext`, `CallerInterface`, `CallInterface`, procedure-designator conversion, variable conversion, mutable-box association/reallocation/deallocation, intrinsic call lowering, custom intrinsic handling, multi-image/coarray helpers, mangling/type conversion, and array assignment wrappers.
- FIR builder/factory APIs: `FirOpBuilder`, `ExtendedValue`, box/array/character/complex factories, `genScalarAssignment`, `genRecordAssignment`, shape/lower-bound/extent readers, `createBox`, `readBoxValue`, mutable-box reads/sync, temp creation, and helper conversions.
- FIR dialect ops: `ArrayLoadOp`, `ArrayMergeStoreOp`, `ArrayUpdateOp`, `ArrayAmendOp`, `ArrayModifyOp`, `ArrayAccessOp`, `ArrayCoorOp`, `CoordinateOp`, `FieldIndexOp`, `EmboxOp`, `EmboxCharOp`, `EmboxProcOp`, `ReboxOp`, `ShiftOp`, `ShapeOp`, `ShapeShiftOp`, `SliceOp`, `DoLoopOp`, `IfOp`, `ResultOp`, `LoadOp`, `StoreOp`, `AllocMemOp`, `FreeMemOp`, `AbsentOp`, `IsPresentOp`, `NoReassocOp`, `UndefOp`, and arithmetic ops.
- Runtime builders: character compare/copy, derived initialize/destroy, assignment runtime (`AssignTemporary`, `CopyOutAssign`), contiguity checks, inquiry helpers, and ragged-array allocation.
- Front-end/evaluate APIs: expression variants, procedure refs, constants, designators, array refs, components, substrings, descriptor inquiries, statement-function metadata, actual arguments, type categories, ranks, symbol collection, whole-symbol/component extraction, contiguity checks, vector-subscript checks, and constant extents.

## Risks and TODOs Visible in This Chunk

Correctness risks and incomplete paths:

- Floating comparison signaling/quiet behavior is acknowledged as incomplete for IEEE NaN cases.
- `arrayLoadExtValue` has a TODO for pointer/allocatable/component paths requiring dereference and type-parameter generation.
- BOZ scalar lowering is TODO.
- Structure constructors do not support component length parameters, polymorphic components, allocatable component deep copy, or procedure pointer component assignment in this path.
- Descriptor rank and stride inquiry, type-parameter inquiry, and assumed-rank details are TODO.
- Character array concatenation and several dynamic character length cases are TODO.
- PDT/derived type length parameters are repeatedly unsupported for temps, optional scalar copies, allocatable assignment RHS length gathering, array temps, and contiguous optional arguments.
- Polymorphic array temps and several polymorphic argument cases are TODO or intentionally lose dynamic type information.
- Copy-in/copy-out has complex runtime-conditional behavior; descriptor copies use runtime assignment helpers by default and inline loops only with the option set.
- Optional allocatable/pointer and optional polymorphic box handling relies on precise presence tests and box type conversions; mistakes here can produce invalid descriptor reads or wrong absence semantics.
- Elemental procedure lowering rejects dynamically optional elemental arguments in several cases.
- Parentheses around array arguments in elemental calls is TODO and explicitly notes skipped copy-in/copy-out analysis.
- Mask lowering with ragged arrays depends on explicit loop stack shape and careful insertion-point restoration.
- Vector subscripts note undefined behavior for repeated updates and cannot be used while creating fir.box values.
- Slice projection has FIXME notes around lower bounds for components.
- The chunk ends while constructing boxed substring/slice behavior, leaving the rest of array-reference lowering unresolved in this report.

## Unresolved Cross-Chunk References

The following symbols or behavior are referenced in this chunk but not fully visible before line 5785:

- Completion of `ArrayExprLowering::genarr(const ExtValue &, ComponentPath &, mlir::Value)`, which should finish slice construction, array-load creation, and element fetch/update behavior.
- Definitions later in `ArrayExprLowering` for `genOptionalArrayFetch`, `genarrForwardOptionalArgumentToCall`, `nextPathSemantics`, `isBoxValue`, `isLeftHandSide`, `setLoweredProcRef`, `setPointerAssignmentBounds`, `setUnordered`, `isUnordered`, and the actual data members for pointer bounds/state.
- Later lowering of `DataRef`, `ComponentPath`, nested component paths, substring-on-array references, parent component updates, and pointer-assignment array references.
- Public `Fortran::lower::createSome...` wrapper functions near the end of the file, which expose `ScalarExprLowering` and `ArrayExprLowering` to the rest of lowering.
- Array constructor lowering and buffer-size option use are not covered by this chunk.

