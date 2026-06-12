# Research: sources/gcc/gcc/m2/mc-boot/Gdecl.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_44dfb7f8e2f5_0001: lines 1-11042
- chunk_e6efd7c02c56_0002: lines 11043-21060
- chunk_19c7dad86aae_0003: lines 21061-27923

## Synthesized Findings

### chunk_44dfb7f8e2f5_0001 lines 1-11042

# Chunk Research: chunk_44dfb7f8e2f5_0001

Source path: `sources/gcc/gcc/m2/mc-boot/Gdecl.cc`
Line range: 1-11042

## Scope

This chunk is the opening part of the generated GNU Modula-2 `decl` module implementation. It establishes the AST node taxonomy, node payload records, global compiler-declaration state, public `decl_*` API prototypes, a large static helper prototype block, and the first implementation block. The implemented code in this range covers allocation, scope/module/type construction helpers, enum/const fixup queues, intrinsic recognition, expression construction and type inference, output stream setup, name qualification, expression emission for C and Modula-2, string/literal escaping, enum/name output, and the start of C parameter type emission.

The source file continues well beyond this chunk. Many public APIs are only declared here and are implemented after line 11042. This report does not describe later implementations except where this chunk directly calls or depends on them.

## Main APIs and Entry Points

- Public `extern "C"` declarations expose the parser-facing AST/declaration API: module lookup and state (`decl_lookupDef`, `decl_lookupImp`, `decl_lookupModule`, `decl_setMainModule`, `decl_setCurrentModule`), scope management (`decl_enterScope`, `decl_leaveScope`, `decl_lookupInScope`, `decl_lookupSym`), type/const/var/procedure construction (`decl_makeType`, `decl_putType`, `decl_makeConst`, `decl_makeVar`, `decl_makeProcedure`, `decl_makeProcType`), parameter and expression construction (`decl_makeVarParameter`, `decl_makeNonVarParameter`, `decl_addParameter`, `decl_makeBinaryTok`, `decl_makeUnaryTok`, `decl_makeFuncCall`), statement construction (`decl_makeIf`, `decl_makeWhile`, `decl_makeFor`, `decl_makeCase`, `decl_makeReturn`), language selection (`decl_setLangC`, `decl_setLangCP`, `decl_setLangM2`), and final output (`decl_out`).
- Static allocator/lifetime helpers implemented here include `newNode`, `disposeNode`, `newGroup`, `initGroup`, `killGroup`, `dupGroup`, and `equalGroup`.
- Static module/scope construction helpers include `makeDef`, `makeImp`, `makeModule`, `initDecls`, `addTo`, `export_`, `addToScope`, `addModuleToScope`, `isLocal`, and `isDefForC`.
- Static declaration/type construction helpers include `putVarBool`, `checkPtr`, `makeVariablesFromParameters`, `addProcedureToScope`, `putProcTypeReturn`, `putProcTypeOptReturn`, `makeOptParameter`, record/variant helpers, enum helpers, const-expression helpers, and intrinsic builders.
- Static expression helpers include `isUnary`, `isBinary`, `makeUnary`, `makeBinary`, `doMakeBinary`, `foldBinary`, `getExprType`, `doGetExprType`, reference builders/checkers, and string concatenation helpers.
- Static output helpers include `openOutput`, `closeOutput`, `write_`, `writeln`, `doIncludeC`, `getFQstring`, `getFQDstring`, `doConstC`, `needsParen`, `doUnary`, `doBinary`, `doPolyBinary`, `doExprC`, `doExprCup`, `doExprM2`, literal/string output helpers, C name mangling cache helpers, and early parameter helpers through the start of `doParamTypeNameModifier`.

## Node and State Model

- `decl_nodeT` is the central discriminant for AST/declaration nodes. It covers expression lists, calls, statements, base types, compound types, declarations, modules, statements, operators, references, identifier lists, variable declarations, set values, and opaque casts.
- `decl_nodeRec` stores `kind`, a large union of node-specific records, and token-position metadata in `decl_where` (`defDeclared`, `modDeclared`, `firstUsed`).
- Scope-like records keep both a symbol tree and ordered indices: `decl_scopeT` has `symbols`, `constants`, `types`, `procedures`, and `variables`; module/definition/implementation records embed `decl_scopeT` plus imported-module lists and enum/const fixup state.
- Ordered child collections use `Indexing_Index` for expression lists, statements, record fields, variants, enum fields, parameters, set values, and fixup queues.
- Name lookups and collision checks use `symbolKey_symbolTree`; identifier lists use `wlists_wlist`; formatted/generated strings use `DynamicStrings_String` and `nameKey_Name`.
- Opaque type/cast state is represented on many nodes by `decl_opaqueCastState`, but most opaque logic is only prototyped in this chunk and implemented later.

## Control Flow

### Initialization and Allocation

`newNode` allocates a `decl_nodeRec` through `Storage_ALLOCATE`, optionally zeroes it with `libc_memset`, initializes the node kind and source-position fields, and halts on allocation failure. Group allocation uses a freelist (`freeGroup`) and initializes three topological-output queues (`todoQ`, `partialQ`, `doneQ`) with `alists_initList`.

`initDecls` builds a fresh scope record. `makeDef`, `makeImp`, and `makeModule` construct module-like nodes, initialize imported-module and fixup indices, clear completion/visited flags, initialize declaration scopes, and defer comment-pair setup to `initPair`, whose definition is outside this chunk.

### Scope and Symbol Insertion

`addTo` derives a node name with `decl_getSymName`, inserts it into the scope symbol tree if no duplicate exists, and also appends the node to the correct ordered category list. Duplicate declarations report through `mcMetaError`. `addToScope` inspects the top of `scopeStack` and dispatches to procedure, module, definition, or implementation scope storage. Definition scopes additionally call `export_`.

`addModuleToScope` adds an imported module to the current declaration scope only when no symbol of the imported module name is already visible. `importEnumFields` imports enumeration fields into a module-like scope, reporting implicit-import clashes.

### Declaration Construction

Parameter handling creates parameter nodes separately from the shadow variables used inside generated procedure bodies. `makeVariablesFromParameters` walks an identifier list, creates variables with `decl_makeVar`/`decl_putVar`, marks them as initialized parameters, and relies on normal scope insertion side effects. `checkMakeVariables` creates those variables only for implementation/program modules and only before a procedure is marked built.

Record and variant helpers maintain both ordered field lists and lookup trees. `putFieldRecord` inserts fields into records or variant fields, checks duplicate names for normal records, adds variant field names to the parent record lookup tree, and initializes field C-name cache state. `putFieldVarient`, `putVarientTag`, `getParent`, and `getRecord` link nested variant structures back to their record ancestry.

Enum and const-expression construction is module-aware. `doMakeEnum` and `doMakeEnumField` add enum nodes and fields to the current module's enum fixup queue. `doMakeConstExp` creates a unary `decl_constexp` placeholder and adds it to the current module's const fixup queue. `getNextFixup`, `getConstExpComplete`, and the reset/get public prototypes indicate later chunks iterate these queues.

### Intrinsics and Expression Typing

`checkIntrinsic` maps calls on built-in symbols and type nodes into AST intrinsic nodes. It handles casts, `VAL`, `MIN`/`MAX`, `HALT`, address/size/type-size, conversions, character operations, complex operations, set/array/procedure intrinsics, allocation/disposal, `LENGTH`, and `THROW`. Some cases record required C support through `keyc_*` helpers.

`makeUnary`, `makeBinary`, and `doMakeBinary` validate operator kinds and initialize unary/binary payloads. `foldBinary` special-cases string/char constant concatenation for `+`, resolving constants and const expressions into a newly built string node.

`getExprType` first asks the public `decl_getType` API and then falls back to `doGetExprType`. `doGetExprType` has a large kind switch: base type nodes return themselves; aliases, variables, constants, fields, arrays, pointers, procedure calls, operators, intrinsics, set values, and references map to their result type. Statement/module nodes are invalid expression inputs and halt.

### Output and Name Emission

`openOutput` reads the configured output target from `mcOptions_getOutputFile`, uses stdout for `-`, otherwise opens an output file with `SFIO_OpenToWrite`, and installs the destination in `mcStream`. `closeOutput` combines stream output and closes non-stdout files.

Name emission distinguishes raw names, C-renamed names, fully qualified names, and definition-qualified names. `getFQstring`/`getFQDstring` qualify exported or forced-qualified nodes with their scope name unless the definition module is unqualified or `mcOptions_getIgnoreFQ` suppresses qualification. `doCname` caches `keyc_cname` results in node-local `decl_cnameT` records.

`doIncludeC` emits header includes for definition modules unless extended opaque mode suppresses them, then marks the definition scope's declarations as done with `addDoneDef` from a later chunk.

### C and Modula-2 Expression Emission

`needsParen` classifies node kinds for parenthesization. `doUnary`, `doBinary`, `doPolyBinary`, `doSetSub`, `doPreBinary`, and `doPostUnary` emit operator forms and delegate back into `doExprC`/`doExprCup`.

`doExprC` is the main C expression dispatcher in this chunk. It emits constants, unary/binary operators, casts, set membership, references, literals, variables, arrays, calls, procedures, set values, base/system types, and type names. It delegates many specialized cases to helpers declared here but implemented later (`doValC`, `doAdrC`, `doSizeC`, `doFuncHighC`, `doFuncExprC`, `doBaseC`, `doSystemC`, `doTypeNameC`, and others).

`doExprM2` is the parallel Modula-2 expression dispatcher for a smaller set of node kinds. It emits Modula-2 spellings such as `NIL`, `TRUE`, `FALSE`, `NOT`, `ADR`, `SIZE`, `DIV`, `MOD`, selector syntax, and `VAL`/`CAST`-style prefix forms.

Array and set emission include nontrivial lowering rules. `doArrayRef` handles unbounded arrays differently from fixed array records and subtracts the declared lower bound for fixed arrays. `doSetValueC` lowers set literals into bit shifts and ORs; `doInC` lowers membership to shifted-bit masking.

### Strings and Literals

Literal emission translates Modula-2 numeric suffixes: character literals ending in `C`, hex ending in `H`, and binary/octal-like values ending in `B`. `toCstring`, `toCchar`, `replaceChar`, `countChar`, and `lenCstring` provide string escaping and length accounting. `doStringC` now uses cached `stringF.cstring`/`stringF.cchar` fields and selects C string vs C char output based on `isCharCompatible`.

## State Mutated

- Allocation and queue state: `freeGroup`, `globalGroup`, and per-group `todoQ`, `partialQ`, `doneQ`.
- Output state: `outputFile`, `outputState`, `doP`, and the `mcStream` destination.
- Language and generation state: `lang`, `simplified`, `mustVisitScope`, `tempCount`, and `globalNode`.
- Built-in node globals: base types, intrinsic procedures/functions, system types, complex helpers, `nilN`, `trueN`, `falseN`, `haltN`, `charStarN`, `constCharStarN`, and module globals such as `mainModule`, `currentModule`, `defModule`, `systemN`, and `m2rtsN`.
- Scope/universe state: `scopeStack`, `defUniverseI`, `modUniverseI`, `modUniverse`, `defUniverse`, and `baseSymbols`.
- Node-local mutable state: declaration scopes, type aliases and hidden/opaque/internal flags, procedure parameter lists and return metadata, record/variant field lists, enum fixup lists and low/high fields, constant fixup placeholders, expression cached result types, opaque cast state, comment pairs, and cached C names.
- External side effects: `keyc_use*` calls record required generated support headers/features for GCC types, `NULL`/boolean macros, complex helpers, throw support, `PROC`, and C library headers.

## Dependencies

- Generated Modula-2 runtime and support headers: `GStorage.h`, `Gmcrts.h`, `GM2RTS.h`, `GASCII.h`, `GsymbolKey.h`, `GnameKey.h`, `GIndexing.h`, `Galists.h`, `Gwlists.h`, and many stream/string/formatting modules.
- Diagnostics and assertions: `GmcDebug.h`, `GmcMetaError.h`, `GmcError.h`, `M2RTS_HALT`, `CaseException`, and `ReturnException`.
- Output formatting: `GmcPretty.h`, `GmcStream.h`, `GSFIO.h`, `GFIO.h`, `GFormatStrings.h`, `GDynamicStrings.h`, `GStringConvert.h`, and `GStrLib.h`.
- Code generation options and support emission: `GmcOptions.h`, `Gkeyc.h`, `GmcComment.h`, and `Glibc.h`.
- Many helpers declared in this chunk but implemented later are essential dependencies for the implemented code, including `initPair`, `initNodeOpaqueState`, `assignNodeOpaqueCastState`, `castOpaque`, `flushOpaque`, `isBitset`, `getMin`, `doSubtractC`, `doTypeNameC`, `doOpaqueModifier`, `isForC`, `addDoneDef`, and the public `decl_*` functions whose bodies occur later.

## Risks and Invariants

- The file is generated and relies heavily on discriminated-union discipline. Most helpers assume `kind` matches the accessed union arm; bad callers hit `CaseException`, `M2RTS_HALT`, or undefined union access.
- `newNode` zeroes full node records only when `enableMemsetOnAllocation` is true. Correct initialization of every active union field remains necessary, especially for fields later consumed by output or topological sorting.
- `addToScope` assumes `scopeStack` is non-empty and that its top node is a procedure/module/definition/implementation node. Scope stack imbalance would cause hard halts.
- Scope insertion reports duplicate names but still returns the new node. Later code must not assume the symbol tree was updated after a duplicate error.
- Enum and const fixup queues depend on `currentModule` being set correctly while nodes are created. Cross-module leakage would make later fixup iteration return the wrong nodes.
- `getExprType` both queries and mutates cached type fields. This means expression emission can change AST state, including function-call opaque state, and ordering can matter.
- String folding and escaping allocate and replace `DynamicStrings_String` values repeatedly. The generated ownership convention depends on `DynamicStrings_Mark`/`KillString`; misuse in adjacent edits could leak or double-free generated strings.
- `doString` for Modula-2 output emits the raw string and then unconditionally halts. If Modula-2 output reaches a string node through `doExprM2`, this chunk suggests a hard failure path unless later control flow avoids it.
- C array lowering assumes fixed arrays use `.array` storage and unbounded arrays have exactly one index. `doArrayRef` asserts these shape invariants and subtracts lower bounds only for fixed array chains.
- Set lowering uses `1 << (...)` into a word-sized representation. The local comments say only word-sized sets are supported; wider set ranges would be risky unless guarded elsewhere.
- C/C++ output depends on many later opaque-type helpers. This chunk calls `flushOpaque`, `castOpaque`, `doOpaqueModifier`, and `doTypeNameC`, but their invariants are not visible here.
- The chunk boundary cuts off `doParamTypeNameModifier` in the middle of its first condition, so parameter type/name emission cannot be fully assessed from this report alone.

## Unresolved Cross-Chunk References

- Public API definitions for the `decl_*` functions declared between lines 815-2051 begin much later in the file, outside this chunk.
- Static helpers prototyped from roughly lines 2057-5667 are only partly implemented in this chunk. Major later areas include opaque type handling, C type/procedure declaration output, statement output, topological dependency sorting, M2 output, debug helpers, expression duplication, built-in initialization, and module init/fini emission.
- `initPair` is used by module/procedure/comment initialization in this chunk but its body is after this chunk.
- Opaque-cast helpers (`initNodeOpaqueState`, `flushOpaque`, `castOpaque`, `doOpaqueModifier`, `isTypeOpaqueDefImp`, and related routines) are referenced by expression/reference/parameter output but implemented later.
- Type output helpers (`doTypeNameC`, `doBaseC`, `doSystemC`, `doSubtractC`, `getMin`, `isBitset`, and related C type emitters) are required by the expression emitters here and are implemented after line 11042.
- Function-call and intrinsic emitters (`doFuncExprC`, `doValC`, `doAdrC`, `doSizeC`, `doFuncHighC`, `doLengthC`, `doMinC`, `doMaxC`, `doAbsC`, complex emitters, allocation/disposal emitters, and case/statement emitters) are declared here but defined later.
- Built-in node creation (`makeBaseSymbols`, `makeBuiltins`, `makeSystem`, `makeM2rts`, `makeCDataTypes`, and `init`) is only prototyped in this chunk; the actual initialization order for the many global built-in nodes is unresolved here.
- `doParamTypeNameModifier` starts at line 11040 and continues after the chunk, so this report cannot confirm how unbounded non-`VAR` parameter names are completed.


### chunk_e6efd7c02c56_0002 lines 11043-21060

# Chunk Research: chunk_e6efd7c02c56_0002

Source path: `sources/gcc/gcc/m2/mc-boot/Gdecl.cc`
Line range: 11043-21060

## Scope

This chunk covers the central C/C++ emission backend for `decl_node` trees in the generated Modula-2 compiler bootstrap source. It begins in the opaque-type cast state helpers and continues through:

- C/C++ type, parameter, variable, procedure, expression, statement, and module-scaffolding emitters.
- Type simplification and declaration ordering helpers.
- Dependency walkers and topological queue processing for declaration output.
- AST visitor helpers used to populate dependency queues.
- Debug formatting for dependency queues and node descriptions.

The chunk starts immediately after a preceding name-output helper and ends inside `scaffoldDynamic`, so both boundaries have cross-chunk dependencies.

## APIs And Entry Points

- Opaque cast state APIs:
  - `initOpaqueCastState`, `initNodeOpaqueCastState`, `setOpaqueCastState`, `setNodeOpaqueVoidStar`.
  - Query helpers `nodeUsesOpaque`, `getNodeOpaqueVoidStar`, `getOpaqueFlushNecessary`, `getNodeOpaqueFlushNecessary`.
  - Cast emitters `makeOpaqueCast`, `flushOpaque`, `castOpaque`, `forceCastOpaque`, `forceReintCastOpaque`.
- Opaque policy helpers:
  - `isTypeOpaqueDefImp`, `isParamVoidStar`, `isRefVoidStar`, `isReturnVoidStar`, `isVarVoidStar`, `isDeclInImp`, `doOpaqueModifier`.
  - These decide whether opaque types are printed as public `void *` or implementation-only `__opaque`.
- C type and declaration emission:
  - Parameters: `doParamC`, `doVarParamC`, `doOptargC`, `doParameterC`.
  - Procedure types and typedefs: `doProcTypeC`, `doCompletePartialProcType`, `outputCompletePartialProcType`, `doTypeOrPointer`, `doTypedef`, `doTypesC`, `doCompletePartialC`.
  - Type printers: `doBaseC`, `doSystemC`, `doArrayC`, `doPointerC`, `doRecordC`, `doSubrangeC`, `doSetC`, `doTypeC`, `doTypeNameC`, and name-specialized helpers.
  - Special external type handling: `isGccType`/`doGccType` for `tree` and `location_t`; `isCDataType`, `isCDataTypes`, `doCDataTypes`, `doCDataTypesC` for `CDataTypes.CharStar` and `ConstCharStar`.
  - Variables and procedure headers: `doDeclareVarC`, `doVarC`, `doProcedureHeadingC`, `doPrototypeC`, `doProcedureC`, `outProceduresC`.
- Statement and expression emission:
  - Statement dispatcher: `doStatementsC`.
  - Statement emitters: `doReturnC`, `doAssignmentC`, `doCompoundStmt`, `doIfC`, `doElsifC`, `doForC`, `doRepeatC`, `doWhileC`, `doCaseC`, `doLoopC`, `doExitC`.
  - Function call/argument logic: `doFuncExprC`, `doFuncCallC`, `doFuncParamC`, `doFuncArgsC`, `doProcTypeArgsC`, `doFuncUnbounded`, `doFuncHighC`, `checkSystemCast`, `castPointer`.
  - Intrinsics: `doIntrinsicC`, `doInc`, `doDec`, `doInclC`, `doExclC`, `doNewC`, `doDisposeC`, `doCapC`, `doLengthC`, `doAbsC`, `doValC`, `doMinC`, `doMaxC`, `doReC`, `doImC`, `doCmplx`, `doHalt`.
  - Exception emission: `doException`, `doExceptionC`, `doExceptionCP`.
- Declaration scheduling:
  - Queue mutators: `addTodo`, `queueBlocked`, `addEnumConst`, `populateTodo`.
  - Topological driver: `topologicallyOut`.
  - Completion: `tryComplete`, `tryCompleteFromPartial`, `tryPartial`, `tryOutputTodo`, `tryOutputPartial`.
  - Partial/hidden output: `outputHidden`, `outputHiddenComplete`, `outputPartial`, `outputPartialRecordArrayProcType`.
- Dependency analysis:
  - `allDependants`, `walkDependants`, `doDependants`, and `walk*` functions for each dependency-bearing node class.
  - `visitNode`, `visitDependants`, and `visit*` functions for queue-populating traversal.
- Module scaffolding at the end of the range:
  - `scaffoldStatic` emits `_M2_<module>_init` and `_M2_<module>_fini`.
  - `emitCtor` emits C++ static constructor registration code.
  - `scaffoldDynamic` begins at line 21050 and continues outside this chunk.

## Control Flow

The C emission flow is centered on scoped declaration output followed by procedure/body output:

1. `outDeclsDefC` and `outDeclsImpC` simplify local type graphs, seed `globalGroup->todoQ`, and repeatedly call `topologicallyOut`.
2. `topologicallyOut` expands enum/const dependencies with `populateTodo`, then loops until `globalGroup` stops changing. Each loop attempts full emission from `todoQ` via `tryOutputTodo`, then completion of forward declarations from `partialQ` via `tryOutputPartial`.
3. `tryComplete` emits immediately for enumerations, hidden incomplete types, or nodes whose `allDependants` returns `decl_completed`.
4. If dependencies are not complete, `tryPartial` emits a partial typedef for records, arrays, and procedure types reachable through pointer chains, moves the node to `partialQ`, and schedules the underlying representation type.
5. `tryCompleteFromPartial` later emits the full definition or hidden-pointer completion and moves the node to `doneQ`.

The statement emission flow is a dispatcher:

1. `doProcedureC` enters the procedure scope, emits a heading, opens a body, emits local const/type/variable declarations, copies unbounded value parameters when needed, emits statements, then emits unreachable/exception fallback for non-void procedures depending on `returnException`.
2. `doStatementsC` switches over statement node kind and delegates.
3. Control statements use helper predicates such as `isSingleStatement`, `hasIfAndNoElse`, `hasIfElse`, and `canUseSwitch` to choose compact output, compound statements, switch output, or if-chain output.
4. Return and assignment handling route expression output through type casts and opaque casts when destination/procedure return types require it.

Function call argument control flow is type-sensitive:

1. `doFuncArgsC` maps actual arguments to formal parameters using `getNthParam`.
2. `doFuncParamC` handles unbounded arrays, procedure/proctype arguments, `VAR` parameters, opaque conversions, and generic system casts.
3. Unbounded arrays are passed as pointer plus high bound except for `enableDefForCStrings` in definition-for-C cases.

Dependency analysis uses two related traversals:

- `walkDependants` computes readiness states (`decl_completed`, `decl_blocked`, `decl_partial`, `decl_recursive`) and queues blockers.
- `visitNode` calls a supplied callback on first visit and recursively walks fields to populate queues or discover exported references.

## State And Data

- Global declaration queues are accessed through `globalGroup->todoQ`, `globalGroup->partialQ`, and `globalGroup->doneQ`.
- `topologicallyOut` snapshots queue state with `dupGroup`, compares with `equalGroup`, and frees with `killGroup`.
- Pretty-printing is mostly through the global `doP` plus explicit `mcPretty_pretty p` arguments. Many routines mutate indentation with `mcPretty_pushPretty`, `mcPretty_popPretty`, and `mcPretty_setindent`.
- Opaque state is stored per node in `opaqueState` fields for `decl_opaquecast`, `decl_funccall`, `decl_var`, `decl_array`, `decl_varparam`, `decl_param`, `decl_pointer`, `decl_recordfield`, `decl_componentref`, `decl_pointerref`, `decl_arrayref`, `decl_procedure`, and `decl_proctype`.
- Module/context state influences output:
  - `currentModule`, `defModule`, `lang`, `debugOpaque`, `debugDecl`, `debugTopological`, `mustVisitScope`, `forceCompoundStatement`, `returnException`, `caseException`, `enableDefForCStrings`, `simplified`, `tempCount`.
  - Built-in node globals such as `integerN`, `cardinalN`, `charN`, `wordN`, `addressN`, `booleanN`, `falseN`, `trueN`, `nilN`, `procN`, `ztypeN`, `rtypeN`, `charStarN`, `constCharStarN`.
- Type simplification mutates AST type references. `simplifyType` can replace anonymous record/array/proctype nodes with generated named types `_T<n>` via `makeIntermediateType`; `simplifyVar` propagates the new type to sibling variables from the same declaration list.
- `walkVarientField` mutates `n->varientfieldF.simple` based on child count, affecting later variant field emission.

## Dependencies

Internal dependencies within this chunk:

- Almost all emitters depend on `outText`, `outTextS`, `doFQNameC`, `doDNameC`, `doNameC`, `doNamesC`, and `outKc` from surrounding output infrastructure.
- Type output is mutually recursive: `doTypeC` delegates to record/array/pointer/proctype helpers, while these helpers often call `doTypeC` or `doTypeNameC`.
- Opaque cast decisions depend on type/scope queries and feed assignment, return, parameter, and function-call emission.
- Topological output depends on `allDependants`, and dependency walkers in turn call `addTodo`/`queueBlocked` to mutate `globalGroup`.
- Visitor traversal is used by `includeExternals`, `populateTodo`, and likely callers outside this chunk.

External or earlier/later chunk dependencies visible here:

- Node creation and AST classification helpers: `newNode`, `decl_is*`, `is*` helpers such as `isAssignment`, `isFuncCall`, `isArrayRef`, `isDeref`, `isOrdinal`, `isAProcType`, `isDefForC`, `isLocal`, `getExprType`, `getSetLow`, `getExpList`, `resolveString`, `getParameterVariable`.
- Scope and symbol APIs: `decl_getType`, `decl_skipType`, `decl_getScope`, `decl_getSymName`, `decl_lookupDef`, `decl_lookupExported`, `decl_lookupInScope`, `decl_enterScope`, `decl_leaveScope`, `decl_getMainModule`, `decl_getCurrentModule`.
- Data-structure APIs: `Indexing_*`, `alists_*`, `wlists_*`, `symbolKey_*`.
- Output and string APIs: `mcPretty_*`, `DynamicStrings_*`, `FormatStrings_*`, `SFIO_WriteS`, `FIO_StdOut`, `keyc_*`.
- Diagnostics/runtime APIs: `mcDebug_assert`, `mcMetaError_*`, `mcError_*`, `M2RTS_HALT`, `CaseException`, `ReturnException`, `mcLexBuf_*`.
- `addDone`, `dupGroup`, `equalGroup`, and `killGroup` are used but defined outside this range.
- `scaffoldDynamic` is incomplete in this chunk and continues past line 21060.

## Risks And Edge Cases

- Several helpers assume non-null nodes after narrow checks. Examples include `doTypeC`, `doTypeNameC`, `doDependants`, and many `visit*`/`walk*` functions; callers must preserve invariants or crashes/halts are likely.
- `nodeUsesOpaque` returns `false` for unsupported node kinds, while `getNodeOpaqueVoidStar` halts on unsupported kinds. A caller that asserts `nodeUsesOpaque` first is safer, but mismatched node kind support can still be fragile.
- `setNodeOpaqueVoidStar` asserts `!voidstar` for `decl_componentref` and `decl_pointerref`, making those references incompatible with direct transition to `void *` state.
- `doOpaqueModifier` takes `p` but writes to `doP`, which assumes the global pretty printer matches the argument. This is a maintenance risk if used with a non-global printer.
- `doOptargC` asserts/reads `n->paramF.namelist` despite checking `decl_isOptarg`; this may rely on union layout overlap or generated representation quirks and is risky to refactor naively.
- `isNegative` is a stub that always returns false, so `doSubrangeC` emits `unsigned int` for all subranges unless another path handles signedness elsewhere.
- `lookupConst` ignores its `type` parameter and simply creates literal ints from names like `INT_MIN`, `UINT_MAX`, and `((void *) 0)`. Type correctness depends on downstream literal handling.
- `doFuncUnbounded` special-cases literals, strings, const strings, function calls, unbounded arrays, and fixed arrays; incorrect `getExprType` or `decl_isUnbounded` behavior can produce invalid pointer/high-bound pairs.
- Pointer and system casts are complex and language-mode dependent. `castPointer` emits combinations of `reinterpret_cast`, `const_cast`, and `static_cast`; parenthesis counts are returned to the caller, so any output branch imbalance can corrupt generated C++.
- Topological processing depends on queue equality reaching a fixed point. If a dependency is never resolvable and queue state stops changing, remaining `todoQ`/`partialQ` items are left for debug output rather than causing an immediate error in this chunk.
- `walkDependants` treats revisiting within the same traversal as `decl_recursive`, but many callers only accept `decl_completed`; recursive type graphs rely on `tryPartial` to break cycles.
- `visitSubscript` is empty, so visitor-based queue population ignores `subscriptF.expr`/`type` even though dependency walking handles subscript nodes. This may be intentional or a missed dependency in visitor paths.
- `doStatementsC` has duplicate `decl_isExit` branches; the second is unreachable.
- `emitCtor` appears to emit both a `ctorFunction` and a C++ static object registration pattern, but `ctorFunction` body formatting includes a `doFQNameC` call immediately after printing the function name before `{`, which should be checked against generated output expectations in adjacent chunks.

## Unresolved Cross-Chunk References

- Start boundary: line 11043 is just after a preceding helper that outputs underscores; the local report cannot identify that helper’s full purpose without the previous chunk.
- End boundary: `scaffoldDynamic` begins at line 21050 but its body continues beyond line 21060, so dynamic module initialization/finalization scaffolding is incomplete here.
- The public entry point that chooses `outDeclsDefC`, `outDeclsImpC`, `scaffoldStatic`, `scaffoldDynamic`, and `emitCtor` is outside this chunk.
- The definitions of `decl_node` storage layout, enum `decl_nodeT`, `decl_dependentState`, `decl_group`, and callback wrapper types are outside this range.
- The implementations of expression core emitters (`doExprC`, `doExprCup`, `doCastC`, binary/unary expression helpers) begin before or outside this chunk; this chunk calls them heavily.
- Queue completion helpers `addDone`, `addDoneDef`, `dupGroup`, `equalGroup`, and group initialization/disposal are outside this line range.
- Built-in node initialization for `integerN`, `wordN`, `charStarN`, `constCharStarN`, `falseN`, `trueN`, etc. is outside this chunk, but this chunk assumes those globals are initialized.


### chunk_19c7dad86aae_0003 lines 21061-27923

# Chunk Research: chunk_19c7dad86aae_0003

Source: `sources/gcc/gcc/m2/mc-boot/Gdecl.cc`
Line range: 21061-27923

## Scope

This chunk is the tail of the generated Modula-2 declaration module implementation.  It begins inside C scaffold emission for implementation modules, covers C and Modula-2 output dispatch helpers, debug and expression-duplication helpers, built-in/system initialization, and then defines a large public `extern "C"` API for module lookup, scope management, declaration/type construction, expression/statement construction, language selection, and final output.

The range starts mid-function just before `_M2_<module>_fini` and `emitCtor` for implementation scaffolding, so the beginning of that scaffold helper is a cross-chunk continuation.  It ends at `_M2_decl_fini`, completing the file.

## APIs And Entry Points

Externally visible APIs defined in this chunk include:

- Output/language API: `decl_setLangC`, `decl_setLangCP`, `decl_setLangM2`, `decl_out`, `_M2_decl_init`, `_M2_decl_fini`.
- Module and universe API: `decl_lookupDef`, `decl_lookupImp`, `decl_lookupModule`, `decl_setMainModule`, `decl_getMainModule`, `decl_setCurrentModule`, `decl_getCurrentModule`, `decl_setSource`, `decl_getSource`, `decl_foreachDefModuleDo`, `decl_foreachModModuleDo`.
- Scope and lookup API: `decl_enterScope`, `decl_leaveScope`, `decl_getDeclScope`, `decl_getScope`, `decl_lookupInScope`, `decl_lookupSym`, `decl_import`, `decl_lookupExported`, `decl_addImportedModule`.
- Node classification API: `decl_isDef`, `decl_isImp`, `decl_isImpOrModule`, `decl_isModule`, `decl_isMainModule`, `decl_isConst`, `decl_isType`, `decl_isTypeHidden`, `decl_isTypeOpaque`, `decl_hasHidden`, `decl_isVar`, `decl_isTemporary`, `decl_isExported`, `decl_isLiteral`, `decl_isConstSet`, `decl_isEnumerationField`, `decl_isEnumeration`, `decl_isUnbounded`, `decl_isParameter`, `decl_isVarParam`, `decl_isParam`, `decl_isNonVarParam`, `decl_isOptarg`, `decl_isRecord`, `decl_isRecordField`, `decl_isVarientField`, `decl_isArray`, `decl_isProcType`, `decl_isPointer`, `decl_isProcedure`, `decl_isVarient`, `decl_isSet`, `decl_isSubrange`, `decl_isZtype`, `decl_isRtype`, `decl_isVarargs`, `decl_isSetValue`, `decl_isExpList`, `decl_isStatementSequence`, `decl_isReturn`, `decl_isWhile`, `decl_isExit`, `decl_isLoop`, `decl_isIf`, `decl_isElsif`, `decl_isFor`, `decl_isRepeat`, `decl_isCase`, `decl_isCaseLabelList`, `decl_isCaseList`, `decl_isRange`, `decl_isPointerRef`.
- Type and declaration API: `decl_makeConst`, `decl_putConst`, `decl_makeType`, `decl_makeTypeImp`, `decl_putType`, `decl_getType`, `decl_skipType`, `decl_putTypeHidden`, `decl_putTypeOpaque`, `decl_makeVar`, `decl_putVar`, `decl_makeVarDecl`, `decl_makeEnum`, `decl_makeEnumField`, `decl_makeSubrange`, `decl_putSubrangeType`, `decl_makePointer`, `decl_makeSet`, `decl_makeArray`, `decl_putUnbounded`, `decl_makeRecord`, `decl_makeVarient`, `decl_addFieldsToRecord`, `decl_buildVarientSelector`, `decl_buildVarientFieldRecord`, `decl_getSymName`, `decl_getCardinal`.
- Procedure and parameter API: `decl_makeProcedure`, `decl_putCommentDefProcedure`, `decl_putCommentModProcedure`, `decl_makeProcType`, `decl_putReturnType`, `decl_putOptReturn`, `decl_makeVarParameter`, `decl_makeNonVarParameter`, `decl_paramEnter`, `decl_paramLeave`, `decl_makeIdentList`, `decl_putIdent`, `decl_addVarParameters`, `decl_addNonVarParameters`, `decl_makeVarargs`, `decl_addParameter`, `decl_addOptParameter`, `decl_setNoReturn`.
- Expression and literal API: `decl_makeBinaryTok`, `decl_makeUnaryTok`, `decl_makeComponentRef`, `decl_makePointerRef`, `decl_makeDeRef`, `decl_makeArrayRef`, `decl_getLastOp`, `decl_makeLiteralInt`, `decl_makeLiteralReal`, `decl_makeString`, `decl_makeSetValue`, `decl_putSetValue`, `decl_includeSetValue`, `decl_getBuiltinConst`, `decl_makeExpList`, `decl_putExpList`, `decl_makeConstExp`, `decl_getNextConstExp`, `decl_setConstExpComplete`, `decl_fixupConstExp`, `decl_resetConstExpPos`, `decl_makeFuncCall`, `decl_dupExpr`.
- Statement and comment API: `decl_makeStatementSequence`, `decl_addStatement`, `decl_addCommentBody`, `decl_addCommentAfter`, `decl_addIfComments`, `decl_addElseComments`, `decl_addIfEndComments`, `decl_makeReturn`, `decl_putReturn`, `decl_makeWhile`, `decl_putWhile`, `decl_addWhileDoComment`, `decl_addWhileEndComment`, `decl_makeAssignment`, `decl_putBegin`, `decl_putFinally`, `decl_makeExit`, `decl_makeLoop`, `decl_putLoop`, `decl_makeComment`, `decl_makeCommentS`, `decl_makeIf`, `decl_makeElsif`, `decl_putElse`, `decl_makeFor`, `decl_putFor`, `decl_makeRepeat`, `decl_putRepeat`, `decl_addRepeatComment`, `decl_addUntilComment`, `decl_makeCase`, `decl_putCaseExpression`, `decl_putCaseElse`, `decl_putCaseStatement`, `decl_makeCaseLabelList`, `decl_makeCaseList`, `decl_putCaseRange`, `decl_makeRange`.
- Fixup/position API: `decl_getDeclaredMod`, `decl_getDeclaredDef`, `decl_getFirstUsed`, `decl_isVisited`, `decl_setVisited`, `decl_unsetVisited`, `decl_setEnumsComplete`, `decl_getEnumsComplete`, `decl_resetEnumPos`, `decl_getNextEnum`.

Static helpers defined here include C and M2 emitters (`scaffoldMain`, `outImpInitC`, `outDefC`, `outImpC`, `outModuleC`, `outC`, `doIncludeM2`, `doTypeM2`, `outDefM2`, `outImpM2`, `outM2`), debug helpers (`addDone`, `addDoneDef`, `dbg*`, `doDbg`, `dbg`), comment attachment helpers (`addGenericBody`, `addGenericAfter`, `initPair`), expression duplication helpers (`dupExplist`, `dupArrayref`, `dupPointerref`, `dupComponentref`, `dupBinary`, `dupUnary`, `dupFunccall`, `dupSetValue`, `doDupExpr`), and initialization helpers (`makeSystem`, `makeM2rts`, `makeBitnum`, `makeBaseSymbols`, `makeBuiltins`, `makeCDataTypes`, `init`).

## Output Generation Control Flow

The opening lines finish implementation-module C scaffold emission by printing `_M2_<fqname>_fini`, emitting `impF.finallyStatements`, and calling `emitCtor`.  `scaffoldMain` emits a generated C `main` that calls `M2RTS_ConstructModules` and `M2RTS_DeconstructModules` for the module's symbol name, then returns zero.  `outImpInitC` selects dynamic or static scaffold generation via `mcOptions_getScaffoldDynamic` and conditionally adds `main` via `mcOptions_getScaffoldMain`.

`outDefC` writes definition-module header output.  It opens fragment 1 for the generated comment/GPL/header guard/config/C++ extern block, switches to fragment 3 for includes and declarations, emits an `EXTERN` macro that depends on `_<module>_C`, outputs definition declarations and exported prototypes, closes the guard, then switches to fragment 2 for `keyc_genDefs`.

`outImpC` writes implementation-module C/C++ output.  In `--extended-opaque` mode it suppresses normal includes, includes externals, simplifies all relevant module types, emits full definition-module const/type/procedure content across the definition universe, and emits prototypes for all definition modules.  In normal mode it defines `_<module>_C`, includes the matching header, includes imported modules, includes definition const/type/var/procedure material, emits local implementation declarations, and emits exported definition prototypes for the matching definition module if present.  Both paths then emit local procedure prototypes, procedure bodies, init/fini scaffolding, config output, and keyc definitions.

`outDeclsModuleC` and `outModuleC` mirror the implementation path for program modules.  Program-module init/fini functions are emitted by `outModuleInitC` from `moduleF.beginStatements` and `moduleF.finallyStatements`.  `outC` is the C-language dispatcher and enters/leaves a `keyc` scope around `outDefC`, `outImpC`, or `outModuleC`.

The Modula-2 output path is less complete.  `outDefM2` emits `DEFINITION MODULE`, imports via `doIncludeM2`, declaration output via `outDeclsDefM2`, and the final `END`.  `outImpM2` emits `IMPLEMENTATION MODULE`, imports, includes definition const/type material, local declarations, and `END`.  `outModuleM2` is empty, so `decl_setLangM2` followed by `decl_out` for a program module produces no module body through this chunk.  M2 procedure type output is also stubbed by `doProcTypeM2` with literal text `proc type to do..`.

## Type, Declaration, And Scope State

The chunk owns major global state setup in `init`: default language `decl_ansiC`, `outputFile = FIO_StdOut`, `doP` pretty-printer initialization, `globalGroup`, `modUniverse`, `defUniverse`, universe indexes, `scopeStack`, built-in/base/system nodes, `M2RTS`, output state, temp counter, and C data type pointer aliases.  `_M2_decl_init` calls this `init`, making it the module initialization entry point.

Module lookup functions are lazy constructors over symbol-key universes.  `decl_lookupDef`, `decl_lookupImp`, and `decl_lookupModule` use `symbolKey_getSymKey`; if no node exists they call `makeDef`, `makeImp`, or `makeModule`, store it in the relevant universe, and append it to `defUniverseI` or `modUniverseI`.  `decl_lookupImp` asserts the returned node is not a program module, and `decl_lookupModule` asserts it is not an implementation module, so `modUniverse` is a shared namespace for implementation and program modules.

The scope stack is index-backed.  `decl_enterScope` rejects re-entering an existing scope with `M2RTS_HALT`, appends to `scopeStack`, and optionally dumps debug scopes.  `decl_leaveScope` removes the current high-index scope.  `decl_getDeclScope` returns the current high-index item without empty-stack protection in this chunk.  `decl_lookupSym` walks the scope stack from innermost to outermost, then falls back to `lookupBase`.

Declaration constructors generally allocate with `newNode`, fill the node-specific fields, set `scope` from `decl_getDeclScope`, and either call `addToScope` or return an unattached type/expression node.  Constants, named types, variables, procedures, and imported nodes are inserted into scopes; compound anonymous types such as subranges, pointers, sets, arrays, records, proc types, literals, expressions, and statements are returned directly.  `initNodeOpaqueState` is called whenever a node's type shape can affect opaque-codegen behavior, notably variables, parameters, proc types, procs with return types, pointer refs, component refs converted from derefs, and function calls.

`decl_getType` and `decl_getScope` are large kind dispatchers that encode semantic contracts for every node kind.  Some nodes return themselves as type (`decl_address`, base types, records, variants, enumerations), some return stored fields (`typeF.type`, `varF.type`, `arrayF.type`, expression `resultType`), and statement/module kinds either return `NULL` scope/type or halt if type is nonsensical.  `decl_skipType` follows type aliases unless the alias is a C data type or an opaque type with no underlying type.

## Constructors And Data Flow

Record and variant construction is stateful.  `decl_makeRecord` creates local symbol storage and a child index.  `decl_makeVarient` creates a variant, links it to a parent record or variant field, and appends it to the parent's child list.  `decl_addFieldsToRecord` adds one record field for each name in an identifier list, attaching variant context when called from a variant field.  `decl_buildVarientSelector` either reports a missing tag, resolves an existing tag by name, or creates a tag record field and records it on the variant.  `decl_buildVarientFieldRecord` creates a variant-field node under a variant and records the parent variant.

Procedure construction is also multi-stage.  `decl_makeProcedure` reuses an existing visible symbol if present, otherwise initializes a procedure with local declarations, parameters index, C-name data, comments, return state, vararg/optarg state, and checking flags.  `decl_paramEnter` resets the parameter count; `decl_addVarParameters` and `decl_addNonVarParameters` either create and append parameter nodes or, after `decl_paramLeave`, verify later headings against the earlier definition through `checkParameters`.  `decl_paramLeave` sets `checking` and marks procedures built for implementation/program modules.  Optional parameters are constructed as a one-name ident list, checked with `checkMakeVariables`, then appended if the procedure is not in checking mode.

Expression constructors map parser tokens and semantic operands into internal node kinds.  `decl_makeBinaryTok` maps reserved tokens to comparison/logical/arithmetic/inclusion binary nodes and uses `booleanN` for boolean operators.  `decl_makeUnaryTok` maps `NOT`, unary plus, and unary minus.  `decl_makeComponentRef` mutates a dereference node into a pointer reference when possible; otherwise it delegates to `doMakeComponentRef`.  `decl_makeArrayRef` walks as many array dimensions as the index expression-list length, reporting a meta error if a dimension is not an array, and stores the resulting element type.

Set, literal, string, and fixup helpers build small AST nodes.  Integer literals ending in `C` become `CHAR`, otherwise `_ZTYPE`; real literals become `_RTYPE`.  Strings store original name, source length, C-string conversion, C length, and optional single-character C char representation.  `decl_makeConstExp` and enum constructors reuse fixup queues after their module is marked complete, otherwise they create new nodes.  Reset/get functions expose those fixup queues through `currentModule`.

Statement constructors create detached AST nodes and then setter functions wire children in.  `decl_addStatement` appends non-null statements to a sequence and automatically appends a generated `decl_unreachable` intrinsic after intrinsic calls marked `postUnreachable`.  Comment APIs either pull body/after comments from `mcLexBuf` and attach them through generic switch helpers, or directly set structured comment pairs for if/while/repeat nodes.  Block setters put begin/finally statements into implementation, program-module, or procedure nodes; however `decl_putFinally` asserts procedures are allowed but its switch has no `decl_procedure` case.

`decl_dupExpr` delegates to `doDupExpr`.  Duplication is intentionally shallow for declarations, type nodes, literals, constants, variables, statements, and blocks, but deep for expression operators, expression lists, function calls, references, and set values.  Function-call duplication copies the computed type and opaque-cast state from the original.

## Dependencies

This chunk depends heavily on helpers and state defined earlier in the same source file: allocation (`newNode`), module constructors (`makeDef`, `makeImp`, `makeModule`), declaration insertion (`addToScope`, `addProcedureToScope`, `addModuleToScope`), topological output (`topologicallyOut`, `includeConstType`, `includeVarProcedure`, `outDeclsDefC`, `outDeclsImpC`, `outProceduresC`), expression builders (`makeUnary`, `makeBinary`, `doMakeComponentRef`, `doGetLastOp`), intrinsic handling (`checkIntrinsic`, `makeIntrinsicProc`, `isIntrinsic`), opaque handling (`initNodeOpaqueState`, `assignNodeOpaqueCastState`, `checkPtr`), fixup queues (`getNextFixup`, `addFixup`, `getConstExpComplete`, `doMakeConstExp`, `doMakeEnum`, `doMakeEnumField`), and output I/O (`openOutput`, `closeOutput`, `write_`, `writeln`).

External module dependencies visible in this chunk include:

- `mcPretty`, `mcStream`, `FIO`, and `DynamicStrings` for generated output and temporary strings.
- `nameKey` and `symbolKey` for interned names and symbol tables.
- `Indexing`, `alists`, and `wlists` for index/list storage.
- `mcOptions` for output/scaffold/header behavior.
- `keyc` for C/C++ keyword/config/prototype support and C++ mode setup.
- `mcComment` and `mcLexBuf` for source comments.
- `mcMetaError`, `mcError`, `mcDebug`, `M2RTS`, and `CaseException`/`ReturnException` for diagnostics and hard failures.
- `mcReserved_toktype` tokens from the parser-facing reserved-word layer.

## Risks And Edge Cases

- The chunk begins in the middle of scaffold emission, so the exact owner function and the first half of `_M2_<module>_init` emission must be resolved from the previous chunk.
- `outModuleM2` is empty and `doProcTypeM2` is a stub, meaning the `decl_pim4` output mode is incomplete for program modules and procedure types in this chunk.
- `outImpC` reassigns `s` in the normal branch after allocating it at function entry.  The branch kills the second allocation, and `outImpC` does not kill the original entry allocation before exit in the visible code.
- `outImpC` prints the header include using `mcPretty_print(doP, ...)` before resetting `doP = p`; this relies on `doP` already matching the active pretty-printer from earlier output setup.
- `decl_addFieldsToRecord` computes `fn` for each field name but looks up `p->recordF.localSymbols` using `n`, the count of names, rather than `fn`.  If not intentional from generated-code translation, duplicate-field detection may be ineffective or keyed incorrectly.
- `decl_putFinally` allows procedures in its assertion but does not handle `decl_procedure` in the switch, so passing a procedure reaches `CaseException`.
- `decl_addOptParameter` returns local `p` even when `procedureF.checking` is true; in that path `p` is not assigned in the visible code.
- `decl_includeSetValue` accepts a high endpoint `h` but only stores `l`; ranges may depend on interpretation or missing earlier/later code, but the visible function ignores `h`.
- Several classification APIs do not consistently assert non-null inputs (`decl_isTemporary`, `decl_isOptarg`, `decl_isVarargs`, `decl_isIf`, `decl_isElsif`, `decl_isWhile`, `decl_isStatementSequence`), while many others do.  Caller-side null discipline is required.
- `decl_makeComponentRef` mutates a `decl_deref` node in place into `decl_pointerref`; any other references to the original deref node will observe the changed kind.
- `decl_getDeclScope` assumes `scopeStack` is non-empty.  Many constructors in this chunk call it directly, so module initialization and parser scope discipline are prerequisites.
- `decl_lookupImp` and `decl_lookupModule` share `modUniverse`; asking for the same name as both an implementation and program module triggers assertions rather than returning two nodes.

## Unresolved Cross-Chunk References

- The full beginning of the static/dynamic scaffold C emission is before line 21061; this chunk only shows the fini tail and `emitCtor` call.
- Data structure definitions for `decl_nodeRec`, field layouts, `decl_scopeT`, `decl_fixupInfo`, and global variables are earlier in the file and required to fully validate all field writes here.
- Core helpers such as `newNode`, `initDecls`, `makeBase`, `makeIntrinsicProc`, `makeDef`, `makeImp`, `makeModule`, `addToScope`, `addProcedureToScope`, `lookupBase`, `checkGccType`, `checkCDataTypes`, `importEnumFields`, `checkMakeVariables`, `checkParameters`, `isDefForCNode`, `isCDataType`, and `isDeclInImp` are defined outside this chunk.
- The C output helpers called from `outDefC`, `outImpC`, and `outModuleC` are mostly earlier: `doCommentC`, `doIncludeC`, `includeExternals`, `includeDefConstType`, `includeDefVarProcedure`, `outDeclsDefC`, `outDeclsImpC`, `doPrototypeC`, `doProcedureHeadingC`, `outProceduresC`, `scaffoldDynamic`, `scaffoldStatic`, and `emitCtor`.
- The topological dependency engine (`simplifyTypes`, `topologicallyOut`, `outputPartial`, `doCompletePartialC`, `doNone`, `doNothing`) is outside this range, so exact ordering and cycle behavior are cross-chunk.
- The parser-facing callers that sequence `decl_paramEnter`, repeated parameter additions, `decl_paramLeave`, `decl_setEnumsComplete`, `decl_resetEnumPos`, `decl_setConstExpComplete`, and `decl_resetConstExpPos` are not visible here.

