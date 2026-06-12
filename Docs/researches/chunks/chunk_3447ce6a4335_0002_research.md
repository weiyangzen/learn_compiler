# Chunk Research: chunk_3447ce6a4335_0002

Source path: `sources/llvm-project/flang/lib/Optimizer/Builder/IntrinsicCall.cpp`
Line range: 6133-9306

## Scope

This chunk is the tail portion of Flang's FIR/HLFIR intrinsic lowering implementation. It begins inside `IntrinsicLibrary::genIeeeValue`, completing the per-real-kind IEEE value table construction and lookup, then defines many `IntrinsicLibrary::gen*` handlers for scalar, transformational, inquiry, character, random, system, coarray, bit, IEEE-adjacent, min/max, and GNU extension intrinsics. It ends with the public helper functions in namespace `fir` that expose intrinsic lowering and selected standalone helpers to other optimizer/builder code.

The code is executable C++ lowering logic, not runtime implementations. Most functions build MLIR/FIR operations directly with `fir::FirOpBuilder`, call `fir::runtime::gen*` wrapper functions to emit runtime calls, or create temporary `fir.box`/mutable-box descriptors that runtime code allocates and fills. The range also includes local static/template helpers used by several intrinsics in this chunk: `genFastMod`, `createBoxForRuntimeBoundInquiry`, `genBoundInquiry`, `hasDefaultLowerBound`, `computeLBOUND`, `genExtremumResult`, `genExtremumloc`, and `genExtremumVal`.

## APIs And Entry Points

Visible `IntrinsicLibrary` member handlers include:

- Bit/integer scalar intrinsics: `genIeor`, `genIor`, `genIshft`, `genIshftc`, `genLeadz`, `genMask`, `genMergeBits`, `genMod`, `genModulo`, `genMvbits`, `genNot`, `genPopcnt`, `genPoppar`, `genShift`, `genShiftA`, and `genTrailz`.
- Character/string intrinsics and procedures: `genIndex`, `genLen`, `genLenTrim`, `genCharacterCompare`, `genRepeat`, `genScan`, `genSplit`, `genTokenize`, `genTrim`, and `genVerify`.
- Array transformational/reduction intrinsics: `genIparity`, `genMatmul`, `genMatmulTranspose`, `genMerge`, `genNorm2`, `genPack`, `genParity`, `genProduct`, `genReduce`, `genReshape`, `genShape`, `genSpread`, `genSum`, `genTransfer`, `genTranspose`, and `genUnpack`.
- Allocation, pointer, descriptor, and inquiry handlers: `genLoc`, `genMalloc`, `genMoveAlloc`, `genNull`, `genPresent`, `genSameTypeAs`, `genShowDescriptor`, `genSize`, `genSizeOf`, `genLbound`, `genUbound`, and `genStorageSize`.
- Numeric/real and floating-point helpers: `genNearest` for `NEAREST`/`IEEE_NEXT_*`, `genNint`, `genRRSpacing`, `genErfcScaled`, `genScale`, `genSetExponent`, `genSign`, `genSind`, `genSinpi`, `genSpacing`, `genTand`, and `genTanpi`.
- Random/time/system/GNU extension procedures: `genIrand`, `genRand`, `genRandomInit`, `genRandomNumber`, `genRandomSeed`, `genPerror`, `genPutenv`, `genRename`, `genSecnds`, `genSecond`, `genRtc`, `genSystem`, `genSystemClock`, `genSleep`, `genTime`, `genTimef`, and `genUnlink`.
- Coarray/MIF handlers: `genNumImages`, `genTeamNumber`, and `genThisImage`.
- Selection and kind inquiry handlers: `genSelectedCharKind`, `genSelectedIntKind`, `genSelectedLogicalKind`, and `genSelectedRealKind`.
- Min/max family: `genMaxloc`, `genMaxval`, `genMinloc`, `genMinval`, and templated `genExtremum` used for scalar `MIN`/`MAX`.

Visible non-member/public APIs at the end of the file are:

- `getIntrinsicArgumentLowering(llvm::StringRef specificName)`, which finds registered lowering rules for generic intrinsic names, PPC intrinsics, or CUDA intrinsics.
- `IntrinsicHandlerEntry::getArgumentLoweringRules()`, which exposes non-default lowering rules for a resolved handler entry.
- `lowerIntrinsicArgumentAs(...)`, which returns a `fir::ArgLoweringRule` for a positional argument.
- `genIntrinsicCall(...)`, the public wrapper constructing an `IntrinsicLibrary` and dispatching by name.
- `genMax`, `genMin`, `genDivC`, `genPow`, and `getUnrestrictedIntrinsicSymbolRefAttr`, helper APIs used outside this file.

## Control Flow

Most handlers follow a repeated lowering pattern:

1. Assert the semantic argument count expected by the front end or intrinsic handler table.
2. Extract raw bases, lengths, ranks, or descriptors from `fir::ExtendedValue` using helpers such as `fir::getBase`, `fir::getLen`, `builder.createBox`, and `fir::BoxValue`.
3. Decide between inline MLIR/FIR operation lowering and runtime-call lowering based on type, rank, optional arguments, or module attributes.
4. For runtime routines that produce allocatable results, create a temporary mutable box with `fir::factory::createTempMutableBox`, pass its IR box to the runtime wrapper, then return `readAndAddCleanUp(...)`.

Important branch shapes visible in this chunk include:

- `genIeeeValue` completes a switch over real bit width and emits a linkonce global table of IEEE class bit patterns if it does not already exist. User calls load the class index from an `IEEE_CLASS_TYPE` field; compiler-generated calls use the supplied index directly. Wide real kinds only store high 64 bits and shift them into place before bitcast.
- `genIndex`, `genScan`, and `genVerify` choose a character-kind-specific scalar runtime path when `KIND` is statically absent, and a descriptor-result runtime path when `KIND` is present.
- Shift and mask intrinsics inline arithmetic/bitwise MLIR operations, with special cases for out-of-range shifts or unsigned result conversion.
- Array intrinsics such as `MATMUL`, `PACK`, `RESHAPE`, `SPREAD`, `TRANSFER`, `TRANSPOSE`, and `UNPACK` allocate result descriptors, call runtime allocation/fill routines, and then register cleanup.
- Reductions split scalar-result and array-result cases using absent `DIM` and rank checks. Some reductions call type-specific scalar runtime functions directly; array-result cases use result mutable boxes.
- `genNearest` has nested FIR `if` regions for result-is-X, zero input, 80-bit runtime `nextafter`, and integer-bit increment/decrement paths. It also conditionally raises IEEE exceptions.
- `genSize`, `genLbound`, and `genUbound` fold constant dimension inquiries when rank and `DIM` are known, otherwise call runtime inquiry helpers. `genSize` also handles dynamically absent optional `DIM` references with an FIR if.
- File/system intrinsics (`PUTENV`, `RENAME`, `SYSTEM`, `UNLINK`) dispatch between function and subroutine forms based on whether `resultType` is present, then optionally store status through a runtime-present output argument.
- `genTokenize` distinguishes the two standardized forms from the element type of the third argument, then passes descriptor-storage addresses to the matching runtime routine and synchronizes mutable boxes after the call.
- Public dispatch helpers at lines 9210-9305 are shallow wrappers that lookup lowering metadata or construct a short-lived `IntrinsicLibrary`.

## State And Data Effects

This chunk mutates IR, not Fortran program state directly. The main state effects are:

- Adds MLIR arithmetic, math, FIR, MIF, and runtime-call operations through `builder`.
- Creates stack temporaries for scalar spills, character temporaries, descriptor storage, mutable boxes, and function-form status values.
- Creates or reuses a module global constant table for `IEEE_VALUE` bit patterns with linkonce linkage.
- Emits stores for procedure-style outputs, including `MVBITS` destination, status arguments in `MOVE_ALLOC`/`PUTENV`/`UNLINK`, `SPLIT` position, temporary logical boxing for optional `BACK`, null box storage for `NULL`, and dummy command status in `SYSTEM`.
- Synchronizes mutable-box state after runtime calls that can update descriptors, especially `MOVE_ALLOC` and `TOKENIZE`.
- Registers cleanup for runtime-allocated temporary results through `readAndAddCleanUp`.
- Emits runtime fatal user errors for invalid lowering/runtime conditions visible here: `NEAREST` with zero `S`, unsupported `STORAGE_SIZE` on absent unlimited polymorphic pointer/allocatable, and fatal lowering errors for malformed `RENAME`/`SECNDS`/`TOKENIZE` arguments.
- Emits IEEE exception side effects in `genNearest` and `genScale` by calling `genRaiseExcept` and, for 80-bit next-up/down, saving/restoring floating-point exception state through `fetestexcept`, `fedisableexcept`, `feclearexcept`, `feraiseexcept`, and `feenableexcept` runtime-call wrappers.

## Dependencies

This chunk depends heavily on earlier definitions in the same file and declarations outside the requested range:

- `IntrinsicLibrary` data members (`builder`, `loc`, `converter`) and dispatch tables are defined earlier in `IntrinsicCall.cpp`.
- Helper functions/macros from earlier chunks are used but not defined here, including `readAndAddCleanUp`, `genReduction`, `genFuncDim`, `genRuntimeCall`, `getRuntimeCallGenerator`, `genAbs`, `genQNan`, `genIsFPClass`, `genIeeeSignbit`, `genRaiseExcept`, `getFieldRef`, `getAddrFromBox`, `isOptional`, `isStaticallyAbsent`, `isStaticallyPresent`, `fir::getBase`, and `fir::getLen`.
- Runtime lowering wrappers in `fir::runtime` provide most complex behavior: array transformational routines, reductions, character scanning/searching, random/time/system calls, bounds/shape/size inquiries, IEEE support, selected-kind inquiries, and error reporting.
- FIR factory helpers provide descriptors, mutable boxes, character temporaries, shape/lower-bound/extent reads, null/unallocated boxes, and allocation/association tests.
- MLIR dialect operations used here include `arith`, `math`, FIR operations (`LoadOp`, `StoreOp`, `IfOp`, `CoordinateOp`, `ResultOp`, `BoxAddrOp`, `ReboxOp`, `AbsentOp`, `IsPresentOp`, `BoxEleSizeOp`), and MIF coarray ops.
- Coarray handlers require `converter->checkCoarrayEnabled()` and MIF ops; the converter pointer must be available for those intrinsic calls.
- Floating-point semantics depend on `builder.getFPMaxminBehavior()`, `builder.getFastMathFlags()`, the module attribute `fir.fast_real_mod`, and runtime IEEE exception constants from the Fortran runtime.
- Public argument-lowering lookup depends on `genericName`, `findIntrinsicHandler`, `findPPCIntrinsicHandler`, `findCUDAIntrinsicHandler`, `IntrinsicHandler`, and `IntrinsicArgumentLoweringRules`, all outside this chunk.

## Risks And Invariants

- Many paths assume semantic checking already validated argument counts, ranks, optionality, and type compatibility. Assertions document those invariants but are not recovery paths in release builds.
- The chunk starts inside `genIeeeValue`; analysis of the function's signature and first table entries requires the previous chunk. The visible portion assumes table constants align exactly with runtime `IEEE_CLASS_TYPE` ordering.
- Inline bit operations can produce poison or undefined behavior if semantic preconditions are violated. Comments explicitly note this for mask/shift-like intrinsics and choose compiler-compatible behavior rather than runtime validation.
- Unsigned integer values are often converted to signless types because MLIR arithmetic ops require signless operands, then converted back. Missing one of these conversions would either fail verification or change signedness semantics.
- Descriptor-result intrinsics rely on the runtime allocating/filling the result and on `readAndAddCleanUp` registering lifetime cleanup. Bypassing this pattern can leak temporaries or return stale boxes.
- Optional argument handling distinguishes statically absent, dynamically absent by null address, boxed absent, and present-by-value forms. Mixing these conventions is a common risk in `INDEX`/`SCAN`/`VERIFY`, `SIZE`, status-output procedures, and random/selected-kind routines.
- `genReduce` infers whether the user operation takes arguments by reference by inspecting defining ops for `fir::EmboxProcOp` or loaded `fir::BoxProcType`; dummy procedure arguments are still a TODO and may not be fully supported.
- `genReshape` requires result rank from the shape argument's compile-time extent and emits a TODO for unknown extent, so dynamic rank reshape remains unresolved here.
- `genThisImage` checks coarray support but still TODOs when the coarray argument form is used.
- `genLenTrim` TODOs for character arrays; scalar character is handled.
- `genExtremumResult` TODOs for index type and character `MIN`/`MAX`; the max/min public helpers assume supported scalar real/integer input.
- Floating-point min/max semantics are controlled by builder settings. Portable mode may lower to compare/select unless fast-math guarantees allow `maxnum`/`minnum`; behavior around NaNs and signed zeros is intentional and fragile.
- `genModulo` uses inline remainder logic for many cases but routes some real cases to runtime based on `Float128Type` and fast-math `ninf`. Changes to fast-math policy can alter exception/NaN/infinity behavior.
- `STORAGE_SIZE` assumes non-absent `KIND` is an `arith::ConstantOp`; nonconstant kind would trip an assertion.
- `TOKENIZE` requires descriptor-address lowering for output arrays. The helper emits fatal errors if it receives a boxed value without descriptor storage.

## Unresolved Cross-Chunk References

- The beginning of `genIeeeValue` and previous IEEE helper implementations are outside this chunk; their setup of `resultType`, constants, `tableName`, and runtime IEEE class ordering must be checked in the preceding chunk for a complete IEEE analysis.
- The main intrinsic handler registry, `IntrinsicLibrary` class declaration, argument lowering rule tables, and dispatch implementation are outside this range, so this chunk alone does not show which Fortran intrinsic names map to each handler.
- Implementations of shared helpers such as `genReduction`, `genFuncDim`, `readAndAddCleanUp`, `getRuntimeCallGenerator`, `genRuntimeCall`, and the presence/absence helpers are outside this chunk.
- Runtime wrapper definitions under `fir::runtime` and the Fortran runtime routines they target are not visible here; actual allocation, descriptor update, I/O/system status values, random behavior, and array algorithm semantics must be verified in runtime sources.
- FIR factory and descriptor invariants are external. This chunk relies on factory helpers to preserve lower bounds, polymorphic dynamic type, nondeferred length parameters, and mutable-box synchronization.
- The end of the namespace closes in this chunk, but include directives, namespace openings, handler declarations, and earlier utility templates are outside the requested range.
