## `sources/llvm-project/clang/test/Sema/attr-capabilities.c`
Purpose: C-side thread-safety capability attribute regression test under `-Wthread-safety`. Important symbols are capability-bearing types (`ThreadRole`, `Mutex`, `MutexUnion`, `CustomName`) and function annotations like `requires_capability`, `assert_capability`, `acquire_*`, `release_*`, `try_acquire_*`; it also checks boolean expressions over capabilities (`!`, `&&`, `||`). Integration role: verifies Sema accepts capability attributes only on supported declarations and diagnoses wrong arity, wrong argument types, and non-capability operands. Risks/study notes: several warnings intentionally document permissive/error-recovery behavior for argument-less method-only attributes and mixed expressions containing non-capability ints.

## `sources/llvm-project/clang/test/Sema/attr-capabilities.cpp`
Purpose: C++ coverage for capability expressions involving `this` and overloaded `operator!`. `Mutex` is a valid `shared_capability("mutex")` class, while `NotACapability` shows how `this` and `!this` are diagnosed when the receiver type is not annotated. Integration role: complements the C test by exercising member-function parsing and C++ operator semantics in thread-safety attributes. Risk/study note: `!this` can type-check either as capability-like via overload or as `bool`, so diagnostics depend on actual annotated type.

## `sources/llvm-project/clang/test/Sema/attr-cfi-salt.c`
Purpose: validates `cfi_salt` under `-fsanitize=kcfi` for declarations, typedefs, redeclarations, and function pointer compatibility. Important cases: macro `__cfi_salt`, matching vs conflicting salts on repeated declarations (`foo`, `baz_fn`, `mux_fn`, `quux_t`), GNU and C++11 attribute spellings, and K&R rejection under `KNR`. Integration role: this is ABI-relevant because the salt becomes part of the function type, so redeclarations and pointer assignments must match exactly. Risks/study notes: the FIXME shows unresolved policy on stacked salts; K&R functions are explicitly rejected.

## `sources/llvm-project/clang/test/Sema/attr-cleanup.c`
Purpose: broad semantic test for `cleanup` on locals. Important symbols are cleanup callbacks `c1`..`c5`, local/global misuse cases, compatibility checks on callback signature and pointee alignment, the special `free` warning path, and interaction with `enforce_tcb`. Integration role: ensures Clang models `cleanup` as a local-variable-only attribute and validates callable target shape before later CFG/lifetime passes rely on it. Risks/study notes: one testcase documents GCC-compatible oddity (`void c4(_Bool)` used for `void*`), and TCB enforcement shows cleanup calls participate in policy checking.

## `sources/llvm-project/clang/test/Sema/attr-coldhot.c`
Purpose: verifies `__hot__`/`__cold__` attachment rules and mutual exclusion. Important configuration is plain `-verify`; symbols are minimal functions/variables chosen to trigger wrong-subject warnings and conflicting redeclaration errors. Integration role: regression coverage for attribute merging across declarations and duplicate/conflicting optimization hints. Study note: both orders are tested so diagnostics remain symmetric.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-bounds-safety-vlas.c`
Purpose: tests `counted_by` flexible-array restrictions specifically under `-fexperimental-bounds-safety`, where semantics are stricter than the baseline mode. Important symbols are structs with flexible array members and arrays of those structs (`buffer_of_structs_with_*_vla`). Integration role: confirms bounds-safety mode upgrades prior warning-style behavior into hard errors when element size is runtime-unknown due to nested FAMs. Study note: the comments explicitly tie this file to `attr-counted-by-vla.c` and highlight mode-dependent divergence.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-off.c`
Purpose: checks that `counted_by` needs late attribute parsing when the count field appears after the annotated member. The `NEEDS_LATE_PARSING` switch flips between a failing declaration order and a succeeding one. Integration role: small focused guard against parser-order regressions in delayed attribute evaluation. Risk/study note: this file isolates name lookup timing, not pointee-type legality.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-struct-ptrs-anon.c`
Purpose: exercises late-parsed `counted_by` lookup through anonymous/named nested structs. Important symbols are `on_pointer_anon_buf`, `on_pointer_nested_anon`, and the rejecting `on_pointer_named_inner`; it also probes currently unsupported non-simple expressions via `sizeof`/`offsetof`. Integration role: validates `GetEnclosingNamedOrTopAnonRecord`-style scope walking once the record is already complete. Risks/study notes: TODOs show expression support is intentionally incomplete even with late parsing.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-struct-ptrs.c`
Purpose: large late-parsing matrix for `counted_by` on struct pointer members. Important cases cover decl-position success, type-position failures due to missing late parsing, pointee legality across incomplete/void/function/FAM-containing types, anonymous scopes, nested pointers, and non-pointer misuse. Integration role: this is the main regression surface for how `counted_by` should behave when field lookup happens after `ActOnFields`. Risks/study notes: many `TODO` comments mark current gaps, especially type-position parsing, parent-scope lookup from anonymous structs, and nested pointer policy under bounds-safety.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-last-field.c`
Purpose: validates `counted_by_or_null` field lookup and type restrictions for pointer members, with both immediate and late parsing modes. Important symbols are the many negative lookup cases (`not_found*`, `found_outside_of_struct`, `non_int_count`, `not_a_c99_fam`) plus accepted incomplete-pointer/function-pointer cases. Integration role: mirrors `counted_by` coverage but for the nullable variant, ensuring same-struct resolution and integer-count requirements are enforced. Study note: the self-referential flexible-array testcase intentionally diverges between immediate and late parsing diagnostics.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-late-parsed-off.c`
Purpose: minimal late-parsing dependency check for `counted_by_or_null`. `NEEDS_LATE_PARSING` causes the pre-count declaration to fail, while the reordered variant succeeds. Integration role: protects parser ordering for the nullable attribute independently of other `counted_by` tests. Study note: like the non-null version, it isolates identifier visibility only.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-late-parsed-struct-ptrs.c`
Purpose: late-parsed matrix for `counted_by_or_null` on struct pointer members. Important symbols parallel the non-null file: valid decl-position cases, type-position failures due to non-late parsing, void/function/FAM restrictions, anonymous-scope lookup failures, nested-pointer TODOs, and non-pointer rejections. Integration role: ensures nullable pointer semantics stay aligned with `counted_by` while keeping distinct diagnostics/warnings (`sized_by_or_null` notes for `void*`). Risks/study notes: current parser behavior still treats type-position uses as declaration attributes, which the comments call out as temporary.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs-completable-incomplete-pointee.c`
Purpose: exhaustive lifecycle test for `__counted_by_or_null` pointers whose pointee types start incomplete and later become complete. Important symbols are `CBBufDeclPos`, `CBBufTyPos`, and union/enum variants; each is exercised through initialization, assignment, arithmetic, indexing, address-taking, call passing, globals, tentative definitions, then re-tested after the type definition appears. Integration role: this is a deep semantic/ABI safety test proving Clang accepts the declaration but blocks use until `sizeof(pointee)` is known, with notes steering users toward `__sized_by_or_null`. Risks/study notes: comments flag current holes around tentative definitions and address-of restrictions under the bounds-safety language model.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs-sizeless-types.c`
Purpose: target-specific rejection test for `counted_by_or_null` with ARM SVE sizeless types. Important symbols are `__SVInt8_t* member` and a plain `__SVInt8_t` field. Integration role: ensures the attribute machinery rejects pointees or fields with no compile-time size even when syntax otherwise fits. Study note: both normal and late-parsed modes are covered, but the semantic outcome should be identical.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-struct-ptrs.c`
Purpose: baseline semantic matrix for `counted_by_or_null` on struct pointer fields without relying on late parsing for declaration order. Important cases include legal complete/incomplete pointers, GNU-extension `void*` warnings, function-pointer vs function-type distinction, pointees with flexible array members, anonymous structs, type-position forms, nested pointers, and non-pointer rejection. Integration role: this is the main non-bounds-safety regression suite for nullable counted pointers. Risks/study notes: comments document current parser quirks where type-position attributes are treated as declaration attributes, allowing some cases that should eventually be rejected.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-vla-sizeless-types.c`
Purpose: verifies `counted_by_or_null` cannot annotate flexible arrays whose element type is sizeless (`__SVInt8_t`). Integration role: complements pointer-focused sizeless tests with array/FAM-specific diagnostics. Study note: the error is intentionally two-part: the attribute kind is wrong for arrays and the element type itself is invalid.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs-completable-incomplete-pointee.c`
Purpose: non-null counterpart to the large incomplete-pointee nullable test. Important symbols mirror the `or_null` file (`CBBufDeclPos`, `CBBufTyPos`, union/enum cases, completed-type retests), but diagnostics recommend `__sized_by` instead. Integration role: proves `__counted_by` declarations can exist on incomplete pointees while all meaningful use is blocked until completion. Risks/study notes: same documented gaps remain around tentative definitions and taking addresses of counted pointers in the bounds-safety model.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs-sizeless-types.c`
Purpose: ARM64/SVE rejection coverage for `counted_by` with sizeless pointees or fields. Important symbols are the same minimal `__SVInt8_t` cases as the nullable variant. Integration role: protects semantic size checks in the non-null attribute path. Study note: diagnostics distinguish “wrong subject kind” from “sizeless field type.”

## `sources/llvm-project/clang/test/Sema/attr-counted-by-struct-ptrs.c`
Purpose: baseline matrix for `counted_by` on struct pointer fields. Important cases include allowed complete/incomplete pointers, `void*` GNU-extension warnings, function pointer vs function type separation, FAM-containing pointees, anonymous scopes, type-position spellings, nested pointers, and non-pointer misuse. Integration role: canonical non-null regression test for field-level counted-pointer semantics. Risks/study notes: several comments mark cases currently accepted only because type-position parsing still behaves like a declaration attribute.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-vla-sizeless-types.c`
Purpose: validates that `counted_by` cannot sensibly annotate a flexible array of ARM SVE sizeless elements. Integration role: catches size-dependent array semantics that would be unsound for sizeless element types. Study note: both immediate and late-parse runs are included, but the failure is purely semantic.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-vla.c`
Purpose: core `counted_by` test for C99 flexible array members. Important symbols cover same-struct field lookup, named/unnamed substruct visibility, outside-struct/global misuse, self-reference, integer-type requirements, pointer-vs-FAM applicability, incomplete/void/function element types, and nested-FAM element-size issues. Integration role: this is the main Sema suite for FAM annotations, including temporary warning behavior for arrays of structs that themselves contain flexible arrays. Risks/study notes: warning text explicitly marks future tightening from warning to error for nested-FAM element cases.

## `sources/llvm-project/clang/test/Sema/attr-counted-by-void-ptr-gnu.c`
Purpose: documents GNU-extension treatment of `void*` with `counted_by` and `counted_by_or_null`, including actual use sites. Important symbols are `test_*_void_ptr_*` structs plus rvalue/assignment/call/pointer-arithmetic helper functions; `__sized_by` is used as the warning-suppression comparison point. Integration role: ensures Clang warns only under `-Wpointer-arith`, stays quiet in bounds-safety mode, and still treats such declarations as usable typed pointers. Study note: this is one of the few tests that checks post-declaration use rather than declaration legality alone.

## `sources/llvm-project/clang/test/Sema/attr-cpuspecific-cpus.c`
Purpose: acceptance list for supported `cpu_specific` CPU names and aliases across ELF and MS-compatible x86_64 targets. Important configuration is `ATTR(X)` switching between `__attribute__` and `__declspec`; all declarations are expected to parse with no diagnostics. Integration role: serves as a catalog regression for target-feature naming accepted by multiversioning. Risk/study note: because there are no behavior checks beyond acceptance, this file mainly guards the option table.

## `sources/llvm-project/clang/test/Sema/attr-cpuspecific.c`
Purpose: comprehensive semantic test for x86 multiversioning via `cpu_specific` and `cpu_dispatch`. Important symbols are many redeclaration/overload cases (`no_default`, `addr_of`, `redecl*`, `dup_procs*`, `bad_overload*`, `good_overload*`, `diff_cc`), plus incompatibilities with `used`, `target`, `overloadable`, and invalid CPU names. Integration role: verifies Clang’s multiversioning model around prototype requirements, call resolution, attribute merging, duplicate CPU detection, and first-use restrictions. Risks/study notes: address-taking of multiversioned functions is deliberately rejected unless resolved as a call; diagnostics around declaration order are especially important here.

## `sources/llvm-project/clang/test/Sema/attr-decl-after-definition-std.c`
Purpose: standard-attribute merging test after a definition, using C23/C++ spellings. `frob` accumulates `[[deprecated]]`, then `[[nodiscard]]`, then `[[maybe_unused]]`; `blob` shows GNU spelling still warns when attached after definition. Integration role: confirms late standard attributes can retroactively affect use diagnostics and AST state while nonstandard spellings remain restricted. Study note: the `FileCheck` AST dump asserts attribute accumulation on redeclaration chains.

## `sources/llvm-project/clang/test/Sema/attr-decl-after-definition.c`
Purpose: older GNU-attribute variant of “attribute after definition” behavior for functions, variables, and structs. Important cases are `foo`, `bar`, and `zed*`, showing matching late attributes can merge while new visibility/constructor/packed information must precede the defining declaration. Integration role: regression coverage for redeclaration merging and conflict diagnostics. Risk/study note: visibility mismatches are errors, whereas merely-late extra attributes are warnings.

## `sources/llvm-project/clang/test/Sema/attr-declspec-ignored.c`
Purpose: checks that attributes placed before `struct/union/enum` keywords are ignored with a placement hint. Important symbols are forward declarations and block-scope declarations of `A/B/C`, plus definition-with-variable cases `D/E/F`. Integration role: protects diagnostics for misattached declaration-specifier attributes rather than silently misapplying them. Study note: both file-scope and block-scope forms are covered to keep warning text consistent.

## `sources/llvm-project/clang/test/Sema/attr-deprecated-c2x.c`
Purpose: C2x/C23 `[[deprecated]]` coverage for functions, variables, struct members, typedefs, and messages. Important symbols are `f`, `g`, `var`, `old_fn`, `foo::x`, `foo_dep`, `bar_dep`, and `i`; it also checks that the GNU-style replacement-argument extension is rejected in standard spelling. Integration role: verifies standard-attribute propagation through redeclarations and member/typedef usage. Study note: deprecated entities may use themselves without warning, matching the GNU behavior test.

## `sources/llvm-project/clang/test/Sema/attr-deprecated-message.c`
Purpose: GNU `deprecated("message")` message propagation test across typedefs, functions, enums, and variables. Important symbols are `INT1/INT2`, `f1/f2`, `Color`, and `g2`, each chosen to show the message appears at use sites. Integration role: ensures deprecation text survives aliasing and redeclaration layers. Study note: `typedef INT1 INT1a;` intentionally warns because the source typedef itself is deprecated.

## `sources/llvm-project/clang/test/Sema/attr-deprecated.c`
Purpose: broad GNU `deprecated` test without and with message-support feature detection. Important symbols cover functions, variables, struct fields, typedefs, enums/enumerators, `sizeof`, casts, arrays, local declarations, deprecated declarations that should suppress duplicate warnings, and typedef redefinition under different C standards. Integration role: this is the main legacy deprecation regression suite for C mode. Risks/study notes: note counts vary by C standard because typedef redefinition rules differ.

## `sources/llvm-project/clang/test/Sema/attr-diagnose-as-builtin.c`
Purpose: validates `diagnose_as_builtin` by mapping user functions onto builtin diagnostic behavior, especially fortify-style overflow checks. Important symbols are `test_memcpy`, `memcpy2`, `mysscanf`, and a long list of failures covering nonexistent/non-builtin targets, wrong arity, non-integer mapping indices, type mismatches, late redeclaration, variadics, and C++ member/template restrictions. Integration role: connects Sema attribute validation to later builtin-format/fortify diagnostics by treating the annotated function as if it were the builtin. Risks/study notes: the file is explicit that parameter types must currently match exactly modulo qualifiers/canonicalization.

## `sources/llvm-project/clang/test/Sema/attr-disable-tail-calls.c`
Purpose: regression test for `disable_tail_calls` syntax, subject kind, and incompatibility with `naked`. Important symbols are `foo1`..`foo5` and a global variable misuse. Integration role: ensures codegen-affecting attributes reject illegal combinations early in Sema. Study note: both declaration orders for the `naked` conflict are covered.

## `sources/llvm-project/clang/test/Sema/attr-endian.c`
Purpose: single negative test ensuring unsupported `endian` is diagnosed as an unknown attribute. Integration role: keeps Clang from silently accepting a non-implemented spelling. Study note: there is no target gating here; the expectation is unconditional ignore-warning.

## `sources/llvm-project/clang/test/Sema/attr-enforce-tcb-errors.cpp`
Purpose: error-focused C++ test for `enforce_tcb` and `enforce_tcb_leaf`. Important cases cover wrong subject kind, wrong arity/type, mutual exclusion for the same TCB identifier, separate-redeclaration conflicts, opposite ordering, and mixed-identifier coexistence. Integration role: protects attribute parsing/merging and the policy-analysis setup before actual call-site warnings are emitted. Risks/study notes: a FIXME notes imperfect recovery when one TCB pair conflicts but another independent TCB should still warn.

## `sources/llvm-project/clang/test/Sema/attr-enforce-tcb.c`
Purpose: core C semantic test for trusted computing base call restrictions. Important symbols are `foo1`..`foo12`, with functions placed in one or more TCBs or leaf TCBs and then calling each other to trigger or suppress warnings. Integration role: checks the call graph analysis that enforces TCB isolation, including merging attributes from multiple redeclarations. Study note: builtins and unevaluated `__typeof(foo11())` uses are intentionally excluded from warnings.

## `sources/llvm-project/clang/test/Sema/attr-enforce-tcb.cpp`
Purpose: C++-specific TCB coverage for methods and templates/specializations. Important symbols are class `C::foo`, template `foo_never_instantiated`, specialized `foo_specialized<int>`, and `foo_specialization_in_tcb` variants. Integration role: ensures TCB diagnostics interact correctly with templates, explicit specializations, and member functions, not just plain C functions. Risk/study note: comments question whether per-method TCB isolation is the right long-term model.

## `sources/llvm-project/clang/test/Sema/attr-error.c`
Purpose: validates the function `error("msg")` attribute. Important cases include wrong arity/type, subject misuse on parameters/statements, compatibility conflict with `warning`, duplicate identical uses, and the rule that the attribute must appear on the first declaration (`foo`). Integration role: protects hard-error diagnostics emitted when marked functions are referenced/called. Study note: the file explicitly documents a deliberate divergence from GCC on redeclarations that add/remove the attribute.

## `sources/llvm-project/clang/test/Sema/attr-external-source-symbol-cxx.cpp`
Purpose: C++ template coverage for `external_source_symbol`. Important symbols are `Class<T>::testExternalSourceSymbol` and the negative `USR=T` case showing `USR` must be a string literal. Integration role: checks attribute parsing on templated member declarations and out-of-line definitions. Study note: only attribute validation is exercised; the definition itself is empty.

## `sources/llvm-project/clang/test/Sema/attr-external-source-symbol.c`
Purpose: validates clause parsing for `external_source_symbol` in GNU and C++11 spellings. Important cases cover 1/2/3/4/5-clause forms, duplicate `generated_declaration`, zero-argument rejection, and misuse on an unnamed block declaration. Integration role: regression coverage for cross-language symbol provenance metadata used by importers like Swift. Study note: this file mainly tests parser bookkeeping, not semantic consumers.

## `sources/llvm-project/clang/test/Sema/attr-flag-enum.c`
Purpose: semantic test for `flag_enum` ranges and derived diagnostics. Important symbols are `flag`, `flag2`, `flag3`, `flag4`, and function `f()` assigning/switching on constants and bitwise complements. Integration role: verifies `IsValueInFlagEnum`-style reasoning for enumerator definitions and later integer-to-enum warnings. Risks/study notes: comments explain the subtle signed/unsigned width interaction that makes `~0x1u` valid in one enum and invalid in another.

## `sources/llvm-project/clang/test/Sema/attr-format-Float16.c`
Purpose: checks format-attribute diagnostics when `_Float16` bypasses default argument promotions. Important symbols are `a`, `b`, and `call_no_default_promotion`; one declaration is intentionally non-variadic to trigger GCC-compat warnings. Integration role: guards format checker type expectations on targets where `_Float16` is supported. Study note: `%f` still expects `double`, so `_Float16` is diagnosed even in a fixed-parameter function.

## `sources/llvm-project/clang/test/Sema/attr-format.c`
Purpose: large general `format`/`format_arg` regression suite. Important symbols cover many accepted and rejected variants of `printf`, `printf0`, `freebsd_kprintf`, `syslog`, `gnu_printf`, `strftime`, function pointers, struct members, variadic/fixed signatures, `va_list`, and GCC diagnostic format kinds. Integration role: this is the core parser+semantic validation for format attributes, including bounds checks on argument indices and type checks on the format parameter. Risks/study notes: duplicate function names like `a2/b2/...` are intentional separate spelling families, not copy-paste errors.

## `sources/llvm-project/clang/test/Sema/attr-format_arg.c`
Purpose: checks `format_arg` propagation into subsequent `printf` checking. Important symbols are `f`, `h`, and `g`, where `printf` sees transformed format strings and still diagnoses empty strings or missing arguments. Integration role: ensures Clang marks return values from annotated functions as format strings for later calls. Study note: multiple `format_arg` attributes on `h` make both source parameters eligible for format validation.

## `sources/llvm-project/clang/test/Sema/attr-function-return-unsupported-target.c`
Purpose: negative target-support test for `function_return` on `s390x-linux-gnu`. Important symbols are functions `x`..`v`, all expected to produce unknown-attribute warnings regardless of argument value. Integration role: ensures unsupported targets do not partially parse or semantically accept the attribute. Study note: even invalid string values are hidden by the target-level “unknown attribute” behavior.

## `sources/llvm-project/clang/test/Sema/attr-function-return.c`
Purpose: x86_64-supported-path test for `function_return`. Important cases are accepted `"keep"`/`"thunk-extern"`, warned-but-parsed unsupported modes (`"thunk"`, `"thunk-inline"`, `"invalid"`), wrong argument type/arity, and wrong subject kind on a variable. Integration role: checks target-specific argument validation distinct from mere attribute availability. Study note: some strings are known syntactically but intentionally unsupported semantically on this target.

## `sources/llvm-project/clang/test/Sema/attr-guard_nocf.c`
Purpose: validates Windows `guard(nocf)` acceptance and misuse diagnostics across MSVC-style and GNU-style spellings, plus non-Windows ignore behavior. Important cases include function definitions, wrong subjects (variables/params/typedefed function pointers), missing/invalid arguments, duplicate arguments, and unsupported identifier `cf`. Integration role: protects Control Flow Guard opt-out parsing for both MS ABI and MinGW frontends. Study note: the non-Windows half expects plain “unknown attribute” for GNU spelling.

## `sources/llvm-project/clang/test/Sema/attr-handles.cpp`
Purpose: tests Fuchsia-style handle lifetime annotations. Important symbols are parameter annotations `acquire_handle`, `use_handle`, `release_handle`, lambda/function pointer forms, wrong-subject warnings, argument parsing failures, and typedef `callback`. Integration role: validates that these attributes attach only where handle-flow analysis expects them, especially output parameters and function/typedef contexts. Study note: `g(int a acquire_handle(...))` is a useful distinction between syntactically parameter-attached and semantically output-only.

## `sources/llvm-project/clang/test/Sema/attr-leaf.c`
Purpose: minimal semantic test for `leaf`. Important cases are valid function declaration `f1`, wrong-arity `f2`, wrong-subject variable `var`, and a function definition `f3` where the attribute currently has no effect. Integration role: keeps parser/subject checks stable for an optimization hint attribute. Study note: the FIXME states Clang could warn on definitions in the same TU but currently does not.

## `sources/llvm-project/clang/test/Sema/attr-lifetimebound-no-crash.cpp`
Purpose: crash-regression test for `[[clang::lifetimebound]]` on a templated subscript operator returning `decltype(data[index])`. Important symbols are `Bar<T>::operator[]` and the trivial `main` use. Integration role: this file exists to prove the attribute does not crash Sema/analysis in this template/decltype path rather than to check warnings. Study note: `expected-no-diagnostics` is the entire contract here.

## `sources/llvm-project/clang/test/Sema/attr-lifetimebound.c`
Purpose: simple functional test that `lifetimebound` affects return-lifetime diagnostics in C99. `f` annotates its parameter, and `g` returns `f(&i)` to trigger the stack-address warning. Integration role: confirms the attribute feeds existing lifetime analysis rather than only parsing. Study note: the example is intentionally tiny because the behavior under test is the downstream warning.

## `sources/llvm-project/clang/test/Sema/attr-likelihood.c`
Purpose: tests placement rules for `[[clang::likely]]` and `[[clang::unlikely]]` on statements and labels. Important cases cover valid `if/switch/do/for/while` placements, declaration misuse, bad `do { } [[unlikely]] while` syntax, label misuse, and odd expression placement (`[[clang::likely]]++x`). Integration role: parser/Sema regression for statement attributes with control-flow semantics. Study note: the label comment shows a known limitation rather than a syntax misunderstanding.

## `sources/llvm-project/clang/test/Sema/attr-loader-uninitialized.c`
Purpose: C-mode validation for `loader_uninitialized` on globals. Important cases include accepted plain/static/hidden globals, rejection of `extern` declarations and initializers, wrong arity, late redeclaration rules, `__private_extern__`, and incomplete types. Integration role: protects object-layout/linker-facing semantics of zero-initialization suppression. Study note: `const` is still allowed in C here, unlike the stronger C++ constructor/triviality checks.

## `sources/llvm-project/clang/test/Sema/attr-loader-uninitialized.cpp`
Purpose: C++ counterpart to loader-uninitialized with extra class/constructor semantics. Important symbols include wrong-subject uses on functions, locals, fields, aggregate vs value initialization (`trivial` vs `nontrivial`), redeclaration behavior, and incomplete types. Integration role: verifies the attribute is limited to global variables with no initializer and trivial default construction requirements in C++. Risks/study notes: two redeclaration tests intentionally end up as redefinitions because such declarations are definitions in C++.

## `sources/llvm-project/clang/test/Sema/attr-long-call.c`
Purpose: MIPS call-model attribute test for `long_call`, `short_call`, `far`, and `near`. Important cases cover wrong arity, wrong-subject warnings, accepted standalone uses, compatible synonym pairs (`long_call`+`far`, `short_call`+`near`), and incompatible pair errors (`far` vs `near`, `short_call` vs `long_call`). Integration role: protects target-specific call lowering attributes and their conflict table. Study note: `far/near` are treated as aliases in this target context.

## `sources/llvm-project/clang/test/Sema/attr-malloc.c`
Purpose: checks the classic `malloc` attribute’s subject and return-type restrictions, and that accepted functions lower to LLVM `noalias`. Important symbols are explicit `malloc`, `xalloc`, `xalloc2`, and pointer-return vs non-pointer-return variants. Integration role: bridges Sema validation with IR generation, as shown by the embedded `grep` expectations for emitted `noalias`. Study note: function-pointer declarations with the attribute are intentionally warned because the attribute applies to the function, not the pointer object.

## `sources/llvm-project/clang/test/Sema/attr-malloc_span.c`
Purpose: validates `malloc_span` on functions returning “span-like” two-field structs. Important symbols are `span`/`span2` accepted layouts and rejecting cases for incompleteness, non-struct returns, extra fields, function pointers, enums/bitints as length fields, and too-narrow integers. Integration role: ensures Clang recognizes a very specific ABI-relevant aggregate shape before enabling any malloc-like reasoning for it. Study note: accepted layouts are flexible about field order and pointer-count member names, but not about count type category/width.

## `sources/llvm-project/clang/test/Sema/attr-maybeundef.c`
Purpose: simple subject/arity test for `maybe_undef`. Important cases are parameter annotations on function declarations/function pointers, wrong-subject warnings on functions/variables/typedefs, and bad-argument rejection. Integration role: keeps this annotation constrained to parameter usage sites expected by later analyses. Study note: both declaration and type-position spellings are represented even though only parameters are valid.

## `sources/llvm-project/clang/test/Sema/attr-micromips.c`
Purpose: MIPS-specific validation for `micromips`/`nomicromips` and conflicts with `mips16`. Important cases are wrong arity, wrong-subject errors, accepted standalone declarations, and conflict diagnostics across both attribute orders and mixed declaration styles. Integration role: guards mutually exclusive code-generation mode switches on MIPS. Study note: unlike some attributes, wrong-subject misuse is an error here, not a warning.

## `sources/llvm-project/clang/test/Sema/attr-mig.c`
Purpose: C semantic test for `mig_server_routine`. Important cases cover wrong subject kind on variables, wrong return types, accepted declarations/definitions returning `kern_return_t`, and wrong-arity rejection. Integration role: validates RPC/MIG-specific routine tagging before any downstream tooling consumes it. Study note: forward declarations and definitions are both exercised to ensure attribute acceptance is not definition-only.

## `sources/llvm-project/clang/test/Sema/attr-mig.cpp`
Purpose: C++ MIG test for virtual methods and C++11 attribute spelling. Important symbols are `MyServer::externalMethod`, invalid-return-type methods, and `cppAnnotatedMethodWithInvalidArgs`. Integration role: extends the C MIG checks into method declarations and attribute syntax variants. Study note: `IOReturn` is typedefed to `kern_return_t` to prove the return-type check follows aliases.

## `sources/llvm-project/clang/test/Sema/attr-min-vector-width.c`
Purpose: validates `__min_vector_width__` argument checking, duplicate-with-different-argument warnings, and function-only subject restriction. Important symbols are `f`..`f6` and global `i` used for the non-constant argument case. Integration role: protects a codegen hint attribute’s parser and redeclaration merge behavior. Study note: the duplicate-attribute case warns rather than errors.

## `sources/llvm-project/clang/test/Sema/attr-minsize.c`
Purpose: minimal subject-kind test for `__minsize__`. `foo` is valid; `var1` shows the function-only restriction. Integration role: tiny regression for an optimization attribute. Study note: Objective-C methods are mentioned in the diagnostic even though this file is plain C.

## `sources/llvm-project/clang/test/Sema/attr-mode-enums.c`
Purpose: tests `mode` on enums, especially that integer modes can complete an otherwise incomplete enum type while vector modes cannot. Important symbols are accepted `CompleteYType*` and rejected `RejectedType*`, plus variable declarations showing incomplete enums become usable once a scalar integer mode is applied. Integration role: protects the special-case interplay between enum completeness and machine modes. Risks/study notes: vector-mode spellings still produce deprecation warnings even as they are rejected for enums.

## `sources/llvm-project/clang/test/Sema/attr-mode-vector-types.c`
Purpose: validates `mode` combined with `vector_size` and deprecated vector-mode spellings. Important symbols are accepted `vec_t1`..`vec_t7`, `v8qi`, `v4sf`, and rejected complex/base-type mismatches like `vec_t8`..`vec_t12` plus unknown `V3QI`. Integration role: ensures mode selection remains coherent with vector element type rules and deprecation policy. Study note: some failures intentionally stack multiple diagnostics: unsupported mode plus base-type mismatch.

## `sources/llvm-project/clang/test/Sema/attr-mode.c`
Purpose: wide architecture-dependent `mode` test covering integers, floats, complex types, enums/struct members, invalid uses, and ABI-sized typedef mapping (`word`, `unwind_word`, `TF/KF/IF/...`). Important symbols are many typedefs (`i16_*`, `f64`, `c16a`, `i64_mode_t`, architecture-conditional `f128*`/`gcc_unwind_word`) plus pointer-conversion helper functions that verify canonical builtin type selection. Integration role: this is the core machine-mode semantic suite, tying parser validation to target ABI expectations. Risks/study notes: much of the file is conditional because the same mode name maps to different underlying builtin types on x86, PPC64, and MIPS ABIs.

## `sources/llvm-project/clang/test/Sema/attr-model.cpp`
Purpose: target-matrix test for the global-variable `model("...")` attribute across loongarch64, x86_64, unsupported CPU targets, CUDA host/device, AMDGPU, and SPIR-V. Important symbols are globals `a`..`i` and function `h`, with diagnostics differentiated by verify prefixes (`unsupported`, `loongarch64`, `x86_64`, `ignored`, `nvptx64-*`). Integration role: verifies both target support/unsupported behavior and the restriction that `model` applies only to non-TLS global variables. Study note: the CUDA host/device split is significant because the same source is expected to diagnose differently depending on which side of a fat binary is being compiled.
