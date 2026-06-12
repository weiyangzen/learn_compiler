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
