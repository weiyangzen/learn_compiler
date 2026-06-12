# Chunk Research: chunk_9b17e31d4293_0002

Source: `sources/llvm-project/flang/lib/Lower/Bridge.cpp`
Line range: 5922-7167

## Scope

This chunk covers the tail of `FirConverter`, including return and branch handling for simple control-transfer statements, evaluation dispatch, function entry and exit setup, module/global lowering helpers, explicit/implicit iteration-space analysis for `FORALL`/`WHERE`, constant-expression name mangling, deferred OpenMP finalization, converter state fields, and the public `LoweringBridge` constructor/destructor plus a cleanup helper.

## APIs and Responsibilities

- `genFIR(const parser::*Stmt&)` overloads at lines 5949-5986 handle `CYCLE`, `EXIT`, and `GOTO` by branching to the current evaluation's `controlSuccessor`, while many structural/end statements are no-ops because surrounding construct lowering or generic block management emits the necessary IR.
- `genFIR(pft::Evaluation&, bool)` at lines 5988-6018 is the per-evaluation dispatcher. It may start the evaluation block, creates a scoped symbol-map frame for constructs inside an OpenACC loop, updates `evalPtr` and source position, then visits the evaluation statement variant.
- `mapDummiesAndResults()` at lines 6020-6078 maps MLIR function entry block arguments to Fortran dummy/result symbols through `mapBlockArgToDummyOrResult()`. It tracks 1-based source dummy positions for debug info, handles character address+length lowering with `CharacterExprHelper::createEmboxChar()`, creates a `fir.dummy_scope` unconditionally, and maps hidden result arguments when present.
- `instantiateVar()` at lines 6080-6087 delegates variable instantiation to `Fortran::lower::instantiateVariable()` and then attaches OpenMP symbol properties for symbols.
- `manageFPEnvironment()` at lines 6089-6157 emits runtime/libm calls and function cleanup callbacks to preserve IEEE exception flags, halting mode, rounding mode, and target-supported underflow mode across procedure calls.
- `startNewFunction()` at lines 6159-6351 creates the function builder and entry setup, maps arguments, handles host association and result variables, creates local blocks, initializes alternate-return state, and optionally branches into alternate-entry lowering.
- `createEmptyBlocks()`, `blockIsUnterminated()`, `startBlock()`, and `maybeStartBlock()` at lines 6353-6409 provide block pre-creation and insertion-point management for the unstructured/structured PFT lowering model.
- `eraseDeadCodeAndBlocks()` and `endNewFunction()` at lines 6411-6446 terminate the lowered procedure, remove unreachable blocks and region dead code, delete the builder, and reset converter state.
- `createBuilderOutsideOfFuncOpAndDo()` at lines 6448-6478 creates a temporary "Sham" function solely to satisfy `FirOpBuilder` assumptions while emitting globals outside a real procedure.
- `lowerBlockData()`, `lowerCommonBlocks()`, `createIntrinsicModuleDefinitions()`, `lowerFunc()`, `lowerModuleDeclScope()`, and `lowerMod()` at lines 6480-6608 drive non-statement lowering for block data, common blocks, intrinsic module constants, functions, module declarations, and contained module procedures.
- Source-location and current-evaluation helpers at lines 6610-6645 maintain `currentPosition`, `evalPtr`, and expression-shape queries.
- `analyzeExplicitSpace()` overloads and `addMaskVariable()` at lines 6651-6850 analyze nested `FORALL`/`WHERE` iteration and mask expressions, register control variables and LHS/RHS expression use, allocate ragged-array headers for `WHERE` masks, and attach cleanup deallocation.
- `getConstantExprManglePrefix()` at lines 6854-6895 returns mangling prefixes for constant array literals, with derived constants using the element type and intrinsic categories visiting the typed constant.
- `finalizeOpenMPLowering()` at lines 6897-6914 processes deferred declare-target information and applies module-level OpenMP `requires` attributes if device code was found.
- Dummy-scope and dummy-symbol helpers at lines 6916-6944 maintain `dummyArgsScope`, `registeredDummySymbols`, and `dummyArgPositions`.
- State fields at lines 6948-7038 define the mutable lowering state owned by `FirConverter`.
- Public bridge APIs at lines 7043-7167 create folding contexts, build/run a PFT, parse MLIR source files, initialize an MLIR module with target/codegen attributes, unregister diagnostics in the destructor, and emit cleanup code into an arbitrary region.

## Control Flow

Function lowering is centered on `lowerFunc()`. It sets source position and `currentFunctionUnit`, iterates every active entry point, calls `startNewFunction()`, lowers each evaluation in `funit.evaluationList` through `genFIR(eval)`, and finalizes with `endNewFunction()`. After all entries, it resets active entry/current function and recursively lowers contained internal procedures.

`startNewFunction()` has a long setup sequence:

1. Pushes function and OpenACC context scopes.
2. Builds a `CalleeInterface`, adds/maps the entry block, and creates a `FirOpBuilder`.
3. Copies lowering options into the builder and sets function linkage/visibility.
4. Installs floating-point environment cleanup for non-main procedures.
5. Maps dummy/result arguments and debug `USE` statements.
6. Binds parent host-associated symbols and instantiates referenced host-module variables, aggregate stores, local variables, primary results, and deferred alternate results.
7. Creates host-association tuples for internal procedures.
8. Resets dummy registration before later cloning-sensitive transformations.
9. Pre-creates global target blocks, restores insertion to the entry block, initializes alternate-return storage, and branches to alternate-entry code when needed.

Per-evaluation lowering first calls `maybeStartBlock()` unless explicitly told the context is already structured. A structured construct that is a branch target starts at its first nested evaluation block; otherwise the evaluation's own block is used. `startBlock()` emits a fallthrough branch from the previous unterminated block, then chooses the start or end insertion point in the target depending on whether it already contains a terminator.

Function exit in `endNewFunction()` sets the current position to the end statement, emits either main-program exit or procedure exit, clears `funit.finalBlock`, runs local region DCE/unreachable-block cleanup, and resets local converter state. The function/openACC context scopes pushed in `startNewFunction()` are not popped in this visible chunk; that is a cross-chunk lifecycle dependency.

## State and Data Flow

- `builder` is null outside active lowering and non-null during function/global helper lowering. It is allocated with `new` in `startNewFunction()` and `createBuilderOutsideOfFuncOpAndDo()`, then deleted in their corresponding exits.
- `localSymbols` stores symbol-to-IR mappings. It receives dummy/result mappings, host association copies, local variable allocations, alternate-return storage, and temporary OpenACC loop construct scopes.
- `dummyArgsScope` is set once per function by `mapDummiesAndResults()` and reset in `endNewFunction()` or the global-builder helper. `registeredDummySymbols` and `dummyArgPositions` are intentionally short-lived through variable instantiation.
- `funit.finalBlock` may be lazily created by return lowering just before this chunk starts and is reset in `endNewFunction()`.
- `primaryFuncResultStorage`, `deferredFuncResultList`, and `resultArg` coordinate multiple-entry function result storage. Non-primary results either map to a hidden result argument or reuse/convert the primary result allocation.
- `explicitIterSpace` and `implicitIterSpace` are shared with assignment lowering outside this chunk. The analysis methods register FORALL control symbols, expression bases, assignment boundaries, WHERE mask variables, and cleanup callbacks.
- OpenMP state is stored in `ompDeviceCodeFound` and `ompDeferredDeclareTarget`; `finalizeOpenMPLowering()` mutates device-code state after deferred declaration processing.
- `literalNamesMap`, `literalExprsStorage`, and `uniqueLitId` store uniqued names for constant expressions, although this chunk only includes the mangling-prefix helper and the field declarations.
- `mlirSymbolTable` is maintained as the module symbol table used by function/global creation and builder operations.

## Dependencies

This chunk depends heavily on APIs defined earlier in `Bridge.cpp` or in other lowering components:

- Earlier `FirConverter` helpers: `mapBlockArgToDummyOrResult()`, `genBranch()`, `genConstructExitBranch()`, `genExitRoutine()`, `genFIRProcedureExit()`, `copySymbolBinding()`, `lookupSymbol()`, `getSymbolAddress()`, `addSymbol()`, `genType()`, `getCurrentLocation()`, `createFIRExpr()`, `getAltReturnResult()`, and bridge accessors.
- PFT and semantic APIs: `FunctionLikeUnit`, `ModuleLikeUnit`, `BlockDataUnit`, `Evaluation`, `Variable`, `getScopeVariableList()`, `getHostModuleVariableList()`, `stmtSourceLoc()`, symbol flags/details, host-association helpers, and `CalleeInterface`.
- FIR/HLFIR/MLIR APIs: `fir::FirOpBuilder`, `fir::DummyScopeOp`, `fir::StoreOp`, `fir::CallOp`, `fir::ConvertOp`, `fir::CoordinateOp`, `fir::runtime::*`, `fir::factory::*`, `mlir::func::FuncOp`, `mlir::Region`, `mlir::Block`, `mlir::IRRewriter`, `mlir::eraseUnreachableBlocks()`, `mlir::runRegionDCE()`, `mlir::ModuleOp`, `mlir::parseSourceFile()`, and `hlfir::YieldOp::ensureTerminator()`.
- Lowering libraries: `ConvertVariable` for `instantiateVariable()`, `defineCommonBlocks()`, `defineModuleVariable()`, and `createIntrinsicModuleGlobal()`; OpenMP lowering for `genOpenMPSymbolProperties()`, `markOpenMPDeferredDeclareTargetFunctions()`, and `genOpenMPRequires()`; expression lowering for explicit/implicit iteration-space consumption.
- Runtime and target metadata: libm/fenv factory calls, underflow runtime calls, target subnormal flushing characteristics, target CPU/features/data layout, relocation/PIE/codegen options, and Flang version/command-line attributes.

## Risks and Edge Cases

- `mapDummiesAndResults()` skips `PassBy::AddressAndLength` for `BIND(C)` by returning before mapping. This is presumably intentional ABI handling, but it means downstream symbol lookup must not require that mapping in such cases.
- `setDummyArgsScope()` asserts there is no existing scope. If multiple entry points or nested helper lowering reuse `FirConverter` state incorrectly, this will trip; the reset in `endNewFunction()` is therefore critical.
- Multiple-entry result handling includes a FIXME and TODO-style comments. Alternate result storage uses bit-width assertions and `fir.convert`; this is assert-only protection and may not produce graceful diagnostics for invalid or unexpected result-type combinations.
- `manageFPEnvironment()` captures `builder` in cleanup lambdas by value through `[=]`, but the captured value is the pointer to the active builder. Correctness depends on cleanup execution before `builder` is deleted and while insertion is at the final exit path.
- `createBuilderOutsideOfFuncOpAndDo()` relies on a temporary function context and manual `dropAllReferences()`/`erase()`. Any callback that leaves references to the dummy function or assumes procedure context would be fragile.
- `eraseDeadCodeAndBlocks()` deliberately avoids folding/code motion because of `omp.target` boundaries. Adding more cleanup here would risk moving operations across OpenMP outlining boundaries.
- `startBlock()` inserts a branch from any unterminated current block before moving. If the caller uses it after an operation that should remain unterminated for region-specific terminators, it may introduce unintended control flow.
- `addMaskVariable()` initializes ragged-array headers field-by-field because no zero initializer is used. Field ordering is tied to `getRaggedArrayHeaderType()`, so changes in that factory type must be reflected here.
- `addMaskVariable()` attaches deallocation to `explicitIterSpace.outermostContext()`. It assumes WHERE mask allocation happens while an explicit iteration-space context exists; misuse outside that context could fail or attach cleanup to the wrong lifetime.
- `createIntrinsicModuleDefinitions()` assumes the intrinsic module scope is the first global child after walking from the first PFT unit's parent. This is a structural assumption about semantic scope layout.
- `lowerModuleDeclScope()` emits a `TODO` for non-allocatable saved coarrays outside the main program, making that source pattern unsupported in this path.
- The constructor's optional diagnostic handler prints diagnostics directly to `llvm::errs()` and always returns success, so it changes diagnostic presentation globally for this context while registered.

## Unresolved Cross-Chunk References

- The start of the visible return-statement lowering is outside this range. Lines 5922-5946 depend on earlier code that establishes `loc`, `funit`, `stmt`, and return-result behavior before alternate-return storage and final-block branching.
- `FirConverter::run()` is referenced by `LoweringBridge::lower()` but only its location was outside this chunk. It determines top-level ordering among intrinsic module definitions, common blocks, modules, functions, and final OpenMP processing.
- Function/openACC context scope popping is not visible here, despite `startNewFunction()` pushing scopes. The matching cleanup is likely in code outside this range or in context destructors and should be verified when merging file-level behavior.
- OpenACC-specific helpers used near the range boundary and in `genFIR(eval)` (`isInOpenACCLoop()`, `setInsertionPointAfterOpenACCLoopIfInside()`, `genEarlyReturnInOpenACCLoop()`, `openAccCtx()`) are defined elsewhere and control important region-sensitive behavior.
- Assignment lowering that consumes `explicitIterSpace`/`implicitIterSpace` appears earlier in `Bridge.cpp` around assignment statement lowering. This chunk only performs the analysis and state setup.
- `getConstantExprManglePrefix()` is included here, but the call sites that populate `literalNamesMap`, own `literalExprsStorage`, and increment `uniqueLitId` are outside the range.
- Module/common/global creation details are delegated to `ConvertVariable.cpp`; this chunk only schedules those operations and supplies a builder context.
- Deferred OpenMP declare-target information is accumulated outside this chunk; `finalizeOpenMPLowering()` only consumes it.
