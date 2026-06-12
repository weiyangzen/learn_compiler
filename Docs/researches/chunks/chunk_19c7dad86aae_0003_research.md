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
