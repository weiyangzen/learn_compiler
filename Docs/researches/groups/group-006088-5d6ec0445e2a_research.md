## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-clause-ast.cpp`
Purpose: AST-shape regression test for compute constructs on `parallel`, `serial`, and `kernels`; it runs with `-ast-dump`, repeats through PCH, and checks clause nodes plus instantiated-template lowering. Important symbols are `NormalFunc`, `TemplFunc`, `InstTy`, and `Instantiate`, covering `default`, `if`, `self`, and many `reduction` operators; dependencies are Clang OpenACC AST dumping and `FileCheck`. Integration role: proves both dependent and instantiated clause expressions are preserved in AST form. Risks/study notes: very brittle to dump ordering/spelling, and it is a good map of which clause expressions stay dependent vs become implicit casts or resolved member calls.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copy-clause.c`
Purpose: semantic validation for compute-construct `copy` clauses in C under `-verify`. Important coverage includes deprecated aliases `pcopy`/`present_or_copy`, valid varlist forms, sub-array bounds diagnostics, loop-directive rejection, pointer-array corner cases, and modifier validation in `ModList`; dependencies are Clang’s expected-warning/expected-error harness. Integration role: locks down C parsing/semantic rules for `copy` on `parallel`/`serial`/`kernels`. Risk: diagnostics are string-sensitive, and the pointer-vs-array inference rules here are easy to regress.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copy-clause.cpp`
Purpose: C++ counterpart for compute `copy`, extending coverage to templates, references, NTTPs, and member access. Key symbols are `uses`, `TemplUses`, `NTTP`, and `Inst`; valid cases include dependent arrays and members, while invalid cases assert rejection of unary/constant expressions and non-reference NTTPs. Integration role: checks that C++ template instantiation preserves OpenACC varlist legality. Risk/study: template-dependent acceptance is broader pre-instantiation, so this file is useful for studying where errors are delayed until specialization.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copyin-clause.c`
Purpose: semantic checks for compute `copyin` in C, including alias warnings for `pcopyin` and `present_or_copyin`. Important configuration is `-verify`; notable symbols are `uses` and `ModList`, covering valid readonly usage, invalid modifier names, clause/directive compatibility, and array-section diagnostics. Integration role: captures the `copyin`-specific modifier matrix versus shared varlist rules. Risk: modifier acceptance (`readonly`, `capture`, not `alwaysout`/`zero`) is easy to desynchronize from implementation.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copyin-clause.cpp`
Purpose: C++ semantic coverage for compute `copyin`, mirroring the C file but adding templates and NTTP/reference behavior. Key symbols are `TemplUses`, `NTTP`, and `Inst`, with tests for dependent bounds like `Pointer[:t]` and invalid non-reference NTTPs. Integration role: ensures C++ template-dependent expressions remain accepted or diagnosed at the right phase. Risk/study: compare directly with the C file to isolate C++-only defer-to-instantiation behavior.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copyout-clause.c`
Purpose: validates compute `copyout` in C, including deprecated aliases and `zero` modifier support. Important symbols are `uses` and `ModList`; checks cover legal varlists, invalid casts/expressions, invalid modifier names, loop rejection, and the fact that `alwaysin`/`readonly` are forbidden while `alwaysout`/`zero`/`capture` are allowed. Integration role: defines `copyout`’s semantic contract apart from generic varlist parsing. Risk: modifier-policy bugs will show here before AST-level tests do.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-copyout-clause.cpp`
Purpose: C++ semantic test for compute `copyout`, adding template and NTTP cases to the C baseline. `TemplUses`, `NTTP`, and `Inst` exercise dependent arrays/members, valid pointer sections, and invalid non-reference template constants. Integration role: verifies `copyout` uses the same delayed diagnostics model as other C++ varlist clauses. Risk/study: useful for checking template substitution paths without extra modifier noise.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-create-clause.c`
Purpose: semantic coverage for compute `create` in C, with alias warnings for `pcreate` and `present_or_create`. `uses` and `ModList` check legal arrays/composites, invalid expressions and casts, invalid custom modifiers, and clause/directive legality; only `zero` and `capture` survive the modifier filter. Integration role: anchors `create`’s unique modifier restrictions against the shared varlist parser. Risk: this clause has many “not valid on create” diagnostics, so message churn can be high.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-create-clause.cpp`
Purpose: C++ version of compute `create`, focused on templates, NTTPs, and dependent varlists. Key symbols are `TemplUses`, `NTTP`, and `Inst`; the file shows valid dependent array/pointer forms and invalid unary/non-reference NTTP cases. Integration role: ensures `create` behaves consistently with other C++ data-motion clauses during instantiation. Risk/study: compare with `copy/copyin/copyout/no_create/present` to see shared varlist semantics factored across clauses.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-default-clause.c`
Purpose: validates `default` clause multiplicity and directive applicability in C. `SingleOnly` checks `default(none)` and `default(present)`, duplicate-clause notes, malformed syntax (`expected '('`), and rejection on `loop` and `wait`; the run mode is `-verify`. Integration role: pins clause cardinality rules on compute/data constructs. Risk: mostly parser/diagnostic coverage, so changes to clause ordering or message wording can break it.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-default-clause.cpp`
Purpose: C++ duplicate/default syntax coverage for `default` on compute constructs, with template instantiation through `SingleOnly<int>()`. It checks duplicate detection on `parallel`/`serial`/`kernels` and malformed `default self` parsing. Integration role: confirms template context does not alter the basic clause-counting rules. Study note: this file is intentionally small and parser-centric.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-ast.cpp`
Purpose: AST regression test for `device_type`/`dtype` on compute constructs, including PCH replay. `NormalUses` and `TemplUses` check canonical AST rendering for identifiers like `default`, `nvidia`, `radeon`, `host`, `multicore`, `acc_device_nvidia`, and `*`; `FileCheck` also verifies instantiated template output. Integration role: proves device-type clause information is retained as structured AST, not just diagnostics. Risk: enum/string spelling in dumps is brittle and tied to pretty-printer behavior.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-clause.c`
Purpose: semantic validation for `device_type`/`dtype` syntax, directive applicability, and post-`device_type` clause-order restrictions in C. Important symbols are `uses`, macro `MACRO`, and local `Var/VarPtr`; the file exhaustively checks bad identifiers, invalid directives (`enter data`), and the whitelist of clauses allowed after `device_type`. Integration role: this is a core ordering/compatibility spec for OpenACC clause parsing. Risk/study: extremely diagnostic-heavy and likely to fail on any clause-table refactor.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-clause.cpp`
Purpose: lightweight C++ parser/semantic coverage for `device_type`/`dtype`, including a dependent invalid token sequence `device_type(T::value)`. `TemplUses` enumerates accepted spellings and `Inst` forces template parsing. Integration role: confirms dependent C++ names are still rejected where only identifiers are allowed. Risk: mostly parser behavior, so not much runtime-semantic coverage here.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-deviceptr-clause.c`
Purpose: validates pointer-only semantics for compute `deviceptr` in C. `uses` checks scalars, arrays, array elements, sub-arrays, struct objects, and struct members, with only actual pointer variables or pointer members accepted; it also rejects use on `loop`. Integration role: defines the non-varlist special-case rules for pointer attachment on compute constructs. Risk/study: good reference for how OpenACC distinguishes pointer expressions from pointer-typed lvalues.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-deviceptr-clause.cpp`
Purpose: C++ `deviceptr` coverage, adding templates and a conversion-bearing struct `S` whose conversion operator is intentionally irrelevant because the clause requires pointer variables, not convertible expressions. `Templ` and `inst` assert failures for scalars, arrays, structs, and NTTP refs, while accepting pointer lvalues and pointer members. Integration role: protects the semantic rule that no user-defined conversion should rescue invalid `deviceptr` operands. Risk: easy place for accidental expression-conversion leakage.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-firstprivate-clause.c`
Purpose: semantic checks for compute `firstprivate` in C. `uses` verifies legality on `parallel`/`serial` but not `kernels`, plus accepted arrays/composite members and rejected arbitrary expressions or invalid array sections. Integration role: isolates `firstprivate` from generic private-like handling by asserting directive applicability. Risk: shares most varlist machinery with other clauses, so regressions may surface across many files at once.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-firstprivate-clause.cpp`
Purpose: C++ `firstprivate` testing with templates, NTTPs, and incomplete types. Besides the C baseline, it checks dependent forms in `TemplUses`, NTTP reference vs non-reference behavior, and `incomplete_use` requiring a complete type. Integration role: ensures object-copy semantics enforce completeness in C++ and still reject invalid dependent operands. Study note: this file is a useful contrast with `private`, which has broader acceptance for members and `this`.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-if-clause.c`
Purpose: semantic validation for compute `if` in C, focusing on “scalar condition” rules and parser errors. `BoolExpr` covers invalid type names, struct objects, array-to-bool warning, assignment-in-condition diagnostics, legal pointer/scalar comparisons, combined directives, and `loop` rejection. Integration role: locks `if` to normal C condition semantics inside pragma parsing. Risk: several diagnostics come from core expression analysis rather than OpenACC-specific code.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-if-clause.cpp`
Purpose: C++ condition-conversion coverage for compute `if`. `BoolExpr<T,U>` tests contextual conversion to `bool`, dependent missing members, and user-defined `operator bool`; `Instantiate` forces concrete diagnostics. Integration role: ensures OpenACC `if` uses standard C++ contextual-bool rules in dependent and instantiated cases. Risk/study: a compact reference for how expression Sema is reused under pragmas.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-intexpr-clause-ast.cpp`
Purpose: AST dump coverage for integer-expression clauses on compute constructs, replayed through PCH. `NormalUses` and `TemplUses` cover `num_workers`, `vector_length`, `num_gangs`, `async`, and rich `wait` forms (`queues`, `devnum`), with dependent and instantiated conversions from functions, enums, constructors, and user-defined conversions. Integration role: proves these clause expressions are represented precisely in AST, including optional/null fields on `async`/`wait`. Risk: one of the most brittle AST tests because it depends on exact cast layering and wait-clause internal layout.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-no_create-clause.c`
Purpose: semantic checks for compute `no_create` in C. `uses` exercises accepted varlists and sub-arrays plus invalid arbitrary expressions, pointer-without-length sections, out-of-bounds array sections, and `loop` rejection. Integration role: anchors this presence-only clause against the shared varlist checker. Risk: simple but overlaps heavily with `present/create/copy*`, so duplicated behavior can drift.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-no_create-clause.cpp`
Purpose: C++ mirror for compute `no_create`, with template and NTTP coverage. `TemplUses` and `NTTP` show accepted dependent arrays/pointers and delayed rejection of non-reference constants. Integration role: confirms `no_create` inherits the same dependent-varlist semantics as the other data-motion clauses. Study note: this file is mostly parity coverage rather than clause-specific novelty.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_gangs-clause.c`
Purpose: semantic tests for `num_gangs` in C, including argument-count limits, duplicate detection, and interaction with `device_type` regions and `reduction`. `Test` and `no_dupes_since_last_device_type` cover directive legality (`parallel`/`kernels` only), integer-type checking, max arity differences (1 for `kernels`, 3 for `parallel`), and device-type overlap conflicts. Integration role: defines one of the more complex clause-combination rules in OpenACC Sema. Risk: region-scoped duplicate tracking is subtle and easy to break.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_gangs-clause.cpp`
Purpose: C++ semantic coverage for `num_gangs`, especially implicit/explicit/ambiguous conversions and dependent members. Important symbols are `CorrectConvert`, `ExplicitConvertOnly`, `AmbiguousConvert`, `HasInt`, and `TestInst`; diagnostics distinguish invalid non-integral types, required explicit conversions, and multiple integral conversion candidates. Integration role: ensures integer-expression Sema for `num_gangs` follows C++ overload-conversion rules. Risk/study: this file is the clearest source for conversion-policy expectations.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_workers-clause.c`
Purpose: C semantic checks for `num_workers`, covering duplicates, device-type scoping, integer typing, and directive applicability. `Test` and `no_dupes_since_last_device_type` validate `parallel`/`kernels` legality, `serial`/`loop` rejection, enum acceptance, incomplete-type rejection, and per-device-type conflict tracking. Integration role: parallels `num_gangs` but with single-argument semantics. Risk: clause-region conflict diagnostics depend on normalized device-type names, as seen in the `radEon` case.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-num_workers-clause.cpp`
Purpose: C++ coverage for `num_workers` integer-expression semantics. It tests invalid structs/enums, incomplete classes, implicit conversions, explicit-only conversions, ambiguous conversions, and dependent/static members in `HasInt` through `TestInst`. Integration role: locks C++ conversion behavior for single-expression integer clauses. Study note: compare with `vector_length`; the files are nearly parallel and expose shared helper behavior.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-present-clause.c`
Purpose: semantic validation for compute `present` in C. `uses` covers accepted scalars/pointers/arrays/composite members and rejects arbitrary expressions, pointer sections without inferable length, out-of-range array sections, casts, and `loop` usage. Integration role: defines presence-only varlist legality for compute constructs. Risk: nearly all behavior is shared infrastructure, so this file mainly catches clause-table wiring mistakes.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-present-clause.cpp`
Purpose: C++ mirror for compute `present`, adding templates and NTTP/reference cases. `TemplUses`, `NTTP`, and `Inst` verify dependent array sections and delayed diagnostics on invalid template constants. Integration role: confirms `present` participates in the common C++ varlist pipeline. Study note: useful parity test against `no_create` and `copy*`.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-private-clause.c`
Purpose: broad C semantic test for `private`, which accepts more forms than most varlist clauses. `uses` covers locals, globals, parameters, full arrays, inferred/explicit sections, array elements, composite variables and members, duplicate/mixed private mentions, and invalid arbitrary expressions or illegal directive use (`kernels`, `init`). Integration role: documents the richest varlist grammar among compute clauses. Risk: because `private` allows many shapes, this file is a prime regression detector for section parsing and composite-member handling.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-private-clause.cpp`
Purpose: C++ `private` coverage with templates, `this`, member access, incomplete types, and a prior crash reproducer. Key symbols are `TemplUses`, `NTTP`, `S::foo`, `ThisCrashed`, `incomplete_use`, and `gh192783::use`; accepted forms include `this`, member arrays, and dependent pointer sections. Integration role: validates C++-specific lvalue forms and guards against template-instantiation crashes. Risk/study: the `ThreePtr[A:B][B][B]` and small-integer constexpr section indices are targeted edge cases worth remembering.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-reduction-clause.c`
Purpose: C semantic coverage for `reduction`, including operator/type validity and interaction with `num_gangs`. `uses` tests allowed directives (`parallel`/`serial`), forbidden `kernels`, composite-of-scalars vs nested-composite rejection, array and sub-array legality, invalid member references, and operation-specific failures such as `&` on `float`. Integration role: defines the most type-sensitive varlist clause in this group. Risk: diagnostics depend on synthetic combiner formation, so internal implementation changes can ripple here.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-reduction-clause.cpp`
Purpose: C++ `reduction` coverage extending the C baseline with more array/composite/pointer/complex-type cases and templates. `TemplUses` stresses dependent arrays, multidimensional arrays, invalid pointer-containing composites, `_Complex` exclusions, duplicate reductions, and incomplete-type rejection. Integration role: exercises the recursive “scalar or composite/array of scalars” checker under templates. Study note: this is the densest specification of reduction-type admissibility in the subset.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-self-clause.c`
Purpose: semantic testing for compute `self` in C, both as a bool-like expression and in interaction with `if`. `BoolExpr` enforces scalar-condition parsing; `WarnMaybeNotUsed` checks the warning that `self` has no effect when an `if` clause is true, plus non-warning/error cases when one side fails to build. Integration role: captures a clause-specific warning not covered by generic condition semantics. Risk: warning timing depends on whether erroneous clauses are entered into the AST.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-self-clause.cpp`
Purpose: C++ `self` coverage for contextual-bool conversions and the same “no effect with `if`” warning in templates. `BoolExpr<T,U>` handles conversion rules; `WarnMaybeNotUsed<T>` deliberately combines valid warnings with dependent member errors, and the comment notes diagnostics happen immediately rather than at instantiation. Integration role: guards warning emission order in the presence of dependent expressions. Risk/study: useful for understanding immediate-vs-delayed diagnostic policy.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-varlist-ast.cpp`
Purpose: large AST regression suite for varlist-style compute clauses, replayed through PCH and with deprecated alias warnings disabled. `NormalUses`, `UnInstTempl`, `TemplUses`, `S`, and `STempl` check AST nodes for plain refs, array subscripts, array sections, NTTP substitutions, member expressions, `this`, modifiers on `copy*`/`create*` aliases, and `attach`/`deviceptr`. Integration role: this is the primary AST contract for how OpenACC varlists are represented across ordinary code, templates, and methods. Risk: extremely brittle but high-value for studying AST node choice and template substitution behavior.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-vector_length-clause.c`
Purpose: C semantic tests for `vector_length`, mirroring `num_workers` with duplicates, device-type region conflicts, integer-type checking, and directive legality. `Test` and `no_dupes_since_last_device_type` verify `parallel`/`kernels` support, `serial`/`loop` rejection, enum acceptance, incomplete-type errors, and cross-device conflict notes. Integration role: locks single-expression tuning-clause behavior. Risk: shared helper changes may affect this and `num_workers` simultaneously.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-vector_length-clause.cpp`
Purpose: C++ conversion/instantiation coverage for `vector_length`. It uses the same conversion fixtures as `num_workers` and checks invalid structs, incomplete classes, scoped enums, explicit-only conversions, ambiguous conversions, and dependent/static integer providers in `HasInt`. Integration role: ensures `vector_length` uses the same integer-expression Sema as the rest of the tuning clauses. Study note: nearly a one-to-one oracle for expected C++ conversion diagnostics.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-wait-clause.c`
Purpose: C semantic validation for compute `wait`, including bare `wait`, queue lists, `devnum`, and combined tagged forms. `uses` checks integer-type requirements for each slot, including array and struct failures, and rejects `wait` on `loop`; dependencies are the `-verify` harness and standard expression typing. Integration role: defines the special grammar for tagged wait-argument lists. Risk: parser changes around `devnum:`/`queues:` punctuation are likely to surface here first.

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-wait-clause.cpp`
Purpose: C++ `wait` coverage for ambiguous and explicit conversions plus template-dependent integer expressions. `Test` exercises bad conversions in plain, `queues:`, and `devnum:` forms; `TestInst<T>` checks dependent constructors, typedefs, static values, and missing members. Integration role: ensures each wait-argument position applies the same integer-expression rules under C++ overload resolution. Risk/study: this file is a compact spec for conversion diagnostics in the custom wait grammar.

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-ast.cpp`
Purpose: AST regression test for non-compute OpenACC constructs `data`, `enter data`, `exit data`, and `host_data`, including PCH replay. `NormalFunc` and `TemplFunc` verify construct nodes and simple clause attachments (`default`, `copyin`, `copyout`, `use_device`) in both generic and instantiated template contexts. Integration role: proves data-construct AST nodes exist and attach varlist/default clauses correctly. Risk: comments note some clause legality is incomplete elsewhere, so this is intentionally narrow AST coverage.

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-async-ast.cpp`
Purpose: AST coverage for `async` on `data`, `enter data`, and `exit data`, with PCH replay. `TemplUses` checks plain function-call integer expressions, dependent `T{}` construction, and bare `async`; instantiated output confirms unresolved constructs become functional casts. Integration role: pins AST representation of data-construct async expressions. Risk: depends on exact cast/unresolved-construct formatting in dumps.

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-async-clause.c`
Purpose: semantic checks for `async` on data constructs in C. `Test` covers legal use on `data`/`enter data`/`exit data`, invalid use on `host_data`, integer-type failures, bad argument syntax, duplicate-clause rejection, and same-device-type-region duplicate tracking. Integration role: defines async’s construct applicability and multiplicity outside compute constructs. Risk: device-type-region duplicate logic here should stay aligned with compute-clause handling.

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-attach-ast.cpp`
Purpose: AST regression test for `attach` on `data` constructs, with template instantiation and PCH replay. `NormalUses` and `TemplUses` verify `OpenACCDataConstruct` plus an `attach` clause containing a pointer parameter expression. Integration role: confirms `attach` is represented uniformly for plain and dependent pointer operands. Study note: intentionally minimal and focused on clause-node shape.

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-attach-clause.c`
Purpose: semantic validation for `attach` on data constructs in C. `uses` checks pointer-only acceptance across scalars, arrays, pointer arrays, struct objects, and members, while also asserting directive applicability (`data` and `enter data` yes, `exit data`/`host_data` no). Integration role: this is the data-construct analogue of compute `deviceptr`/`attach` pointer checks. Risk: easy place for mistaken acceptance of array or conversion expressions.

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-copy-ast.cpp`
Purpose: AST regression test for `copy`-family clauses on `data` constructs, with deprecated aliases intentionally kept and warnings suppressed. `NormalUses` and templated `TemplUses` verify clause modifiers (`always`, `alwaysin`, `alwaysout`), NTTP substitution, array sections, and alias spellings `pcopy`/`present_or_copy` in both generic and instantiated AST. Integration role: primary AST contract for data-construct copy-style varlists. Risk: heavy dependence on modifier-printing order and alias node naming.

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-copy-clause.c`
Purpose: semantic validation for `copy` on `data` constructs in C. `uses` covers alias warnings, legal varlists, invalid expressions/sub-arrays/casts, and rejection on `enter data`/`exit data`/`host_data`; `ModList` checks allowed modifiers (`always`, `alwaysin`, `alwaysout`, `capture`) and rejects `readonly`/`zero`. Integration role: defines the data-construct `copy` contract separately from compute constructs. Risk/study: good comparison point with `compute-construct-copy-clause.c` to see where the same clause changes applicability but not core varlist rules.
