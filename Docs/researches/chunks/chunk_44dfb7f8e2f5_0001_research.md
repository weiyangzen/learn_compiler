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
