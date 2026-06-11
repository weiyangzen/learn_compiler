## `sources/llvm-project/clang/test/DebugInfo/CXX/limited-ctor.cpp`
Exercises `-debug-info-kind=constructor` heuristics for when class debug types are emitted as full definitions versus `DIFlagFwdDecl`, using boundary cases `A` through `VTableAndCtor` plus lambdas, deleted/trivial/`constexpr` ctors, retained types, and an Itanium-only vtable+ctor case. It integrates through `FileCheck` on `DICompositeType`, `DICompileUnit.retainedTypes`, and `DISubprogram`; the main regression risk is constructor-homing changing type completeness or lambda treatment, so the most instructive study points are `B`, `H/J`, `DeletedCtors`, and the `ITANIUM` forward-decl expectation.

## `sources/llvm-project/clang/test/DebugInfo/CXX/limited.cpp`
Checks `-flimit-debug-info` class/struct emission policy: `A` is fully described because it is copy-constructed, while `B` and `C` remain forward declarations under pointer/function-pointer-only use. The integration surface is limited debug-info pruning in Clang IR generation; risk is accidental promotion or over-pruning of types when uses become more value-like, and the `new A(*x)` versus pointer-only `B`/`C` patterns are the key contrast.

## `sources/llvm-project/clang/test/DebugInfo/CXX/line-if-2.cpp`
Verifies that `if` conditions with init-statements or simple comparisons attach both the compare and conditional branch to the same lexical-block scope when column info is disabled. It depends on `-debug-info-kind=limited -gno-column-info` and `#line` remapping, and its value is catching scope-splitting bugs in `DILocation`/`DILexicalBlock` generation for modern C++ `if` syntax.

## `sources/llvm-project/clang/test/DebugInfo/CXX/line-if.cpp`
Tests line-table attribution for loop bodies, `if/else` bodies, and loop backedges across range-for, `while`, and `for` forms under `-gno-column-info`. Important symbols are the loop metadata nodes `!llvm.loop` and `DILocation`s `DBG1`..`DBG4`; risk is branch/continuation blocks inheriting the wrong source line, especially around `else` bodies and range-for desugaring.

## `sources/llvm-project/clang/test/DebugInfo/CXX/line.cpp`
Large line-table regression suite for expression-location attribution across assignments, ctor initializer lists, complex numbers, aggregate copies, indexing, placement new, global ctor/dtor cleanup, default arguments, macros, boolean operators, conditional operators, and many other source forms (`f1`..`f25`). It is driven entirely by `#line` remapping plus `FileCheck` on IR instruction `!dbg` attachments, so it guards a broad integration seam between AST expression locations and final LLVM instruction locations; the main study note is that each small function isolates one source construct.

## `sources/llvm-project/clang/test/DebugInfo/CXX/linetable-cleanup.cpp`
Checks that EH cleanup code and merged `ret` instructions still carry useful line information in functions with destructors and early returns. The core dependency is Apple/x86_64 limited debug info with no column info, and the risk is cleanup-generated instructions being attributed to synthetic or stale lines rather than the user-visible `return`/block-closing locations.

## `sources/llvm-project/clang/test/DebugInfo/CXX/linetable-eh.cpp`
Ensures introducing a landing pad does not perturb line-table entries for nearby real code, using `Foo::bar` with a `shared_ptr<Context>` temporary and EH-enabled codegen. The important metadata are the `dbg_declare` sites for `current_address`/`found_it` and the separate `landingpad` cleanup location; this catches line drift between normal code and compiler-synthesized EH paths.

## `sources/llvm-project/clang/test/DebugInfo/CXX/linetable-fnbegin.cpp`
Verifies that template member function `Foo<T>::bar` gets its `DISubprogram.file` and return `DILocation` from the out-of-line definition in `template.hpp`, not the declaration header. This is a source-file ownership test for function-begin debug info, and the main risk is header/definition mixups creating bad breakpoint files or extra lexical blocks.

## `sources/llvm-project/clang/test/DebugInfo/CXX/linetable-virtual-variadic.cpp`
Regression test for variadic virtual function debug info on a target (`sparc64`) that avoids `musttail`, covering both the real override and the compiler-generated thunk. It integrates ABI lowering with line-table-only/directives-only debug emission, and the main risk is missing or malformed `DISubprogram`/`DILocation` on thunks for variadic virtual dispatch.

## `sources/llvm-project/clang/test/DebugInfo/CXX/local-structor-linkage-names.cpp`
Confirms function-local constructors/destructors do not get unified declaration linkage names even when `-gstructor-decl-linkage-names` is enabled. The focal symbols are the local class `Local` inside `HasNestedCtor::HasNestedCtor`; risk is treating local structors like ABI-global ones and emitting misleading `linkageName` metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/loops.cpp`
Checks loop metadata and line locations for range-for, `while`, nested loops, and loop end/start markers when full column info is present. It depends on `!llvm.loop` metadata plus `DILocation` columns, and it helps catch subtle regressions where loop start/end lines or nested-loop backedges collapse onto the wrong source coordinate.

## `sources/llvm-project/clang/test/DebugInfo/CXX/lpad-linetable.cpp`
Verifies a landing pad receives the line number of the closing brace of `main`, not an unrelated interior line, in exception-enabled C++98 code using `std::vector`. This is a focused cleanup-location test for synthesized EH regions; the risk is unusable debugger stepping around function epilogues.

## `sources/llvm-project/clang/test/DebugInfo/CXX/member-call.cpp`
Tests column-accurate call locations in chained member calls `f->foo()->bar()`, expecting distinct `!dbg` columns for the `foo` and `bar` calls on the same source line. It exercises member-call expression decomposition in standalone debug mode; regression risk is collapsing chained calls to a single coarse location.

## `sources/llvm-project/clang/test/DebugInfo/CXX/member.cpp`
A minimal asm-level check that a public data member emits `DW_ACCESS_public`. It relies on textual assembly/grep rather than IR metadata, so its integration role is verifying final DWARF access flags survive past IR.

## `sources/llvm-project/clang/test/DebugInfo/CXX/method-nodebug.cpp`
Confirms a method marked `__attribute__((nodebug))` (`absent`) is omitted from emitted debug info while an ordinary method declaration (`present`) remains. This is a focused filtering test on class method metadata, with low surface area but important behavior for selective debug suppression.

## `sources/llvm-project/clang/test/DebugInfo/CXX/method-spec.cpp`
Checks that an inline method definition used through a call site still produces DWARF with `DW_AT_specification` in the final assembly. It is another end-to-end DWARF property test rather than pure IR metadata, guarding specification/reference linkage for method definitions.

## `sources/llvm-project/clang/test/DebugInfo/CXX/method.cpp`
Exercises rich member-function type metadata: protected method `A::foo`, member-pointer globals `x`/`y`, artificial `this` typing, local variable numbering, and anonymous union parameter `decltype(u)`. It integrates C++ method types, ptr-to-member types, protection flags, and artificial parameter modeling; the main risk is mismatched containing type or malformed member-function signatures.

## `sources/llvm-project/clang/test/DebugInfo/CXX/method2.cpp`
Verifies `-flimit-debug-info` still preserves `const` qualification on member function types (`A::bar(int) const`). The important configuration is limited debug info, and the regression risk is qualifier stripping during type deduplication/pruning.

## `sources/llvm-project/clang/test/DebugInfo/CXX/microsoft-abi-member-pointers.cpp`
Checks that a Microsoft ABI virtual-member-pointer thunk created for `auto b = &Task::Run;` carries a line-table `!dbg` at the source declaration line. It sits at the ABI/debug-info boundary for MS member pointer lowering, where compiler-generated helper functions are easy to leave unannotated.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-abi.cpp`
Validates assorted MS ABI CodeView-facing type metadata for `Foo`: nested type naming, vshape/vptr emission, virtual method descriptors with indices, static member function flags, and optional `CodeViewGHash` module flag. It integrates Clang’s CodeView metadata builder with MS ABI class layout rules; risk is incorrect identifiers, member ordering, or virtual/static annotations.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-anonymous-tag.cpp`
Tests naming of anonymous structs under CodeView when they are exposed through typedefs or variables, expecting synthetic names like `<unnamed-type-test2>` and `<unnamed-type-test3>` while preserving `test1` for the typedef-backed case. The study value is in seeing how anonymous-tag naming depends on the nearest usable declarator.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-bitfields.cpp`
Checks CodeView/DWARF-style member metadata for packed MS bitfields, specifically offset/size/`DIFlagBitField`/`extraData` for `S::x`. It targets layout-sensitive debug emission under `#pragma pack(1)`, where bitfield offset math is a common ABI regression point.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-dtor-thunks.cpp`
Ensures MS ABI scalar deleting destructor thunks for `S`, `T`, and `U` call the real destructors with attached debug locations. It integrates class hierarchy lowering, exported ABI entrypoints, and line-table-only debug info; risk is anonymous/unattributed thunk bodies.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-novtable.cpp`
Verifies `__declspec(novtable)` does not suppress debug representation of the vptr or synthetic `__clang_vtable`-like class structure details in CodeView-style metadata for `Foo`. Important symbols are `_vptr$Foo`, `__vtbl_ptr_type`, and virtual `dummy`; risk is conflating codegen `novtable` behavior with debug-type elision.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-ptr-to-member.cpp`
Covers Microsoft member-pointer inheritance models for data and function members, including single/multiple/virtual inheritance flags and incomplete-class cases that should omit inheritance flags. It is a type-system ABI test centered on `DW_TAG_ptr_to_member_type`; study the size/flag differences between `A`, `C`, `D`, `E`, and the pointer-to-pointer incomplete forms.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-vbase.cpp`
Checks MS ABI debug encoding for virtual bases, primary-base selection, indirect virtual base markers, and dynamic classes without vfptrs. The important integration role is mapping MS layout concepts into `DW_TAG_inheritance` with `offset`, `DIFlagVirtual`, `DIFlagIndirectVirtualBase`, and `extraData`; subtle mistakes here distort class hierarchy views in debuggers.

## `sources/llvm-project/clang/test/DebugInfo/CXX/namespace.cpp`
Comprehensive namespace/import debug-info test covering nested namespaces, inline namespaces, aliases, `using namespace`, imported declarations, forward declarations, and differences between limited, line-tables-only, directives-only, and standalone emission. It hinges on `DINamespace`, `DIImportedEntity`, `DIGlobalVariable`, and `DISubprogram` wiring; the main risk is scope/import loss or incorrect retention under limited debug modes.

## `sources/llvm-project/clang/test/DebugInfo/CXX/nested-exprs.cpp`
Compares non-nested, nested, and column-aware expression location strategies across many constructs: arithmetic chains, multi-decls, loops, `if`, call nesting, range-for, short-circuit `&&`, and returns. This is a policy regression suite for how much source structure Clang preserves in `DILocation`s on different targets/options, and its study value is in the side-by-side `NONEST`/`NESTED`/`COLUMNS` expectations.

## `sources/llvm-project/clang/test/DebugInfo/CXX/nodebug.cpp`
Tests `nodebug` suppression for globals, types, static members, locals, and typedefs using a macro-controlled `NODEBUG` attribute. Integration is broad because it checks not just variable omission but cascading type omission (`S1`, typedefs), so the risk is partial suppression that leaves dangling or unexpectedly retained metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/noreturn.cpp`
Verifies `[[noreturn]]` becomes `DIFlagNoReturn` for standalone subprogram metadata on both a free function and a member function, while an ordinary function does not get flagged. This is a direct source-attribute to debug-flag mapping test; failure mainly affects debugger/unwinder expectations.

## `sources/llvm-project/clang/test/DebugInfo/CXX/nrvo.cpp`
Checks debug variable placement for named return value optimization: with elision, the user variable is described through the return slot with `DW_OP_deref`; without elision, it has an ordinary local alloca. It integrates optimization-sensitive storage decisions with variable location expressions, and it is a good study case for how NRVO changes debugger-visible storage.

## `sources/llvm-project/clang/test/DebugInfo/CXX/nullptr.cpp`
Minimal check that `decltype(nullptr)` maps to `DW_TAG_unspecified_type` named `decltype(nullptr)`. This guards correct type spelling for a fundamental C++11 type that is not a pointer or integer.

## `sources/llvm-project/clang/test/DebugInfo/CXX/object-pointer.cpp`
Exercises object-pointer marking in C++23: implicit `this` on `bar` should be artificial plus `DIFlagObjectPointer`, while explicit object parameter `this Foo&&` on `explicit_this` should be object-pointer-only on the user-visible arg. It integrates newer C++ method syntax with subroutine type and local-variable flags, where misclassification would confuse debugger treatment of object parameters.

## `sources/llvm-project/clang/test/DebugInfo/CXX/objname.cpp`
End-to-end Windows object-file test for `S_OBJNAME` path emission across relative/absolute input and output names, `-working-dir`, `-fdebug-compilation-dir`, `/FA`, and `-save-temps`, using `clang_cl` and `llvm-pdbutil`. It is binary-tooling relevant rather than IR-centric; the risk is embedding the wrong object path in PDB/asm records.

## `sources/llvm-project/clang/test/DebugInfo/CXX/prefix-map-lambda.cpp`
Checks that `-fdebug-prefix-map` rewrites source paths embedded inside synthesized lambda names used in template instantiation debug names. It is a compact privacy/reproducibility test for path remapping in debug type/function names, not just file tables.

## `sources/llvm-project/clang/test/DebugInfo/CXX/programming-language.cpp`
Verifies how Clang chooses `DICompileUnit.language` across DWARF versions and C++ standards, intentionally keeping C++17/20 on `DW_LANG_C_plus_plus_14` for compatibility until newer encodings are broadly safe. This is a policy test, not a type emission test; the comments explain the consumer-compatibility tradeoff.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ptr-to-member-function.cpp`
Covers target-dependent size encoding for pointer-to-member-function types, including incomplete-class pointer-to-pointer cases, on Darwin x64 versus Win32 x64. It lives at the ABI/debug-type boundary, with risk around size omission or mis-sizing of member-function pointers.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ptr-to-ptr.cpp`
Tests pseudo-variable emission for intermediate pointer values under profiling-oriented debug info, covering chained dereferences, casts, references, array indexing, globals, and cases that should not synthesize extra variables. Important symbols are the artificial `DILocalVariable`s (`META1`..`META12`) and `#dbg_value` sites; this guards debugger-friendly reconstruction of transient pointer hops.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ptrauth-member-function-pointer-debuglocs.cpp`
Ensures ptrauth-generated `*_vfpthunk_` functions get a valid `DISubprogram` marked artificial/thunk and a line-0 call-site `DILocation` on the authenticated tail call. It integrates arm64 pointer-auth lowering with debug locations; the main risk is missing `!dbg` on compiler-generated control-flow helpers.

## `sources/llvm-project/clang/test/DebugInfo/CXX/qualifiers.cpp`
Checks debug encoding of ref-qualified const member functions (`const &`, `const &&`) and ptr-to-member variables pointing at them. The key metadata are `DIFlagLValueReference`/`DIFlagRValueReference` on both `DISubprogram` and `DISubroutineType`; this catches qualifier loss in method and member-pointer type formation.

## `sources/llvm-project/clang/test/DebugInfo/CXX/range-for-var-names.cpp`
Verifies generated range-for helper variable names are uniquified (`__range1`, `__begin1`, `__end1`, etc.) across nested loops. This is a debugger usability test for desugared locals; without it, nested range-fors would alias synthetic variable names.

## `sources/llvm-project/clang/test/DebugInfo/CXX/rvalue-ref.cpp`
Checks that rvalue references use `DW_TAG_rvalue_reference_type` when supported, but fall back to ordinary reference type under strict DWARF v3. It is a compatibility test for standard/version-aware type tagging.

## `sources/llvm-project/clang/test/DebugInfo/CXX/scope.cpp`
Exercises lexical block separation for reused variable names across sequential `if`s, `for` conditions/bodies, and range-for desugaring. It focuses on `DILexicalBlock` structure and variable scopes, guarding against scope collapse that would merge distinct locals named `i` or misplace synthetic range-for vars.

## `sources/llvm-project/clang/test/DebugInfo/CXX/scoped-class.cpp`
Regression test ensuring a forward-declared scoped enum nested in a class is emitted once, even though it is created while building its own declaration context. The risk is duplicate `DICompositeType` nodes for the same enum under re-entrant context construction.

## `sources/llvm-project/clang/test/DebugInfo/CXX/scoped-enums.cpp`
Confirms scoped enums carry explicit base types in debug info for default-int and explicit-`unsigned char` cases. It is a straightforward type-encoding test for `enum class` / `enum struct`.

## `sources/llvm-project/clang/test/DebugInfo/CXX/simple-template-names.cpp`
Large policy test for `-gsimple-template-names` modes (`mangled`, `simple`, default/full`) across ordinary templates, function types, lambdas, unnamed entities, non-type parameters, `_BitInt`, conversion operators, and template-template parameters. It integrates pretty-name reconstruction with debug flags like `DIFlagNameIsSimplified`; the main risk is generating non-reconstructible or ambiguous names without correctly falling back to full spellings.

## `sources/llvm-project/clang/test/DebugInfo/CXX/standalone-debug-attribute.cpp`
Checks `__attribute__((standalone_debug))` overrides constructor-mode pruning and forces full type definitions for structs, unions, extern templates, required-complete types, and redeclarations. This is a targeted escape-hatch test for no-standalone-debug optimization heuristics.

## `sources/llvm-project/clang/test/DebugInfo/CXX/static-fns.cpp`
Verifies a namespace-scope `static` function `A::a` is present in debug info with its internal mangled linkage name. It is a compact linkage-vs-debug-name consistency check for internal C++ functions.

## `sources/llvm-project/clang/test/DebugInfo/CXX/static-member.cpp`
Broad static-member debug-info test spanning DWARF4/5, MS/non-MS, constexpr/const static members, enums, anonymous namespace types, templates, canonical declaration lines, and `__clang_vtable`-style static member declarations. Important symbols are `C::a/b/c`, constant members, `anon_static_decl_struct`, `static_decl_templ`, `V::const_va`, and namespace `x::y::z`; risk is wrong `DW_TAG_member` vs `DW_TAG_variable`, missing constant values, or using definition lines instead of declaration lines.

## `sources/llvm-project/clang/test/DebugInfo/CXX/struct-align.cpp`
Checks DWARF5 `align` emission on struct types under combinations of `aligned`, `packed`, and `#pragma pack`. It is layout/debug convergence coverage: source alignment semantics must survive into `DICompositeType.align`.

## `sources/llvm-project/clang/test/DebugInfo/CXX/structor-linkage-names.cpp`
Tests unified ctor/dtor declaration linkage names: enabled by default for Itanium, suppressible by flag, and absent for MS ABI; it also covers inherited constructors in `Derived`. The integration point is declaration-vs-definition `DISubprogram.linkageName` selection across ABI variants, where mixing C1/C2/C4 or D1/D2/D4 forms would mislead debuggers.

## `sources/llvm-project/clang/test/DebugInfo/CXX/structured-binding-bitfield.cpp`
Extensive structured-binding coverage for bitfields (`S0`..`S15`), verifying `dbg_declare` uses `DIExpression` bit extraction with correct signedness, offsets, widths, packing, and CV qualifiers. This is an ABI/layout-sensitive debugger test for decomposition variables, and the most useful study angle is how `DW_OP_LLVM_extract_bits_*` changes across field layouts.

## `sources/llvm-project/clang/test/DebugInfo/CXX/structured-binding.cpp`
Covers structured bindings for aggregates, references, tuple-like types via member/free `get`, arrays, `_Complex`, vector types, and C++23 explicit-object `get`. The important symbols are the bound locals `x1`..`p` and the debug expressions (`DW_OP_plus_uconst`, `DW_OP_deref`); risk is incorrect bound-variable storage modeling or wrong expression locations for decomposed elements.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-alias.cpp`
Tests `-gtemplate-alias` emission of `DW_TAG_template_alias` for a simple alias template `A = X<B, C>`, and how the alias/base names vary with simple/mangled/full template-name policies. The integration seam is between alias template AST info and debug metadata (`extraData` template params); fallback behavior without the flag is ordinary typedef emission.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-align.cpp`
Minimal DWARF5 check that typedef alignment is preserved in debug info (`alchar` aligned to 64 bytes -> `align: 512` bits). It is a simple derived-type alignment test.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-array.cpp`
Smoke test for a former crash when emitting debug info for array-valued template arguments inside `unique_ptr<Vertex<2>[]>`. There are no `FileCheck` assertions; its role is purely “does not assert” coverage for template-array type handling.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-deduction-guide.cpp`
Regression test that deduced class template specialization (`S s1(42)`) and explicit specialization (`S<int> s2(42)`) share the same emitted debug type without crashing. It covers CTAD interaction with global variable debug info.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-explicit-specialization.cpp`
Exercises explicit-instantiation and extern-template completeness rules across `a`..`k`, checking when specialized template types are omitted, forward-declared, or fully defined; it also reruns in line-only modes to ensure no crash. This is a subtle integration test between template instantiation state and limited/constructor debug emission, with `b/c/d/e/f/g/i/j/k` illustrating different completeness triggers.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-fwd.cpp`
Crash/regression test for completing a base template (`Base<int>`) while its derived template (`Derived<int>`) is still incomplete. The expectation is that `Derived<int>` ends up as a full type, not a forward decl, demonstrating safe re-entrant completion logic in template debug emission.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-limit.cpp`
Checks that limited debug info still forms the correct pointer base type for `TC<int>`. This is a small pruning-consistency test: template instantiation identity must survive even when debug info is reduced.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-member.cpp`
Wide-ranging template/member debug test covering member function templates (`add<2>`), nested member types (`outer<foo>::inner`), vtable holders in template types (`virt<elem>`), template params on globals/variable templates, and correct scope linkage for implicit special members. It integrates class completion, nested-context emission, and template parameter recording; the main risk is recursive type construction or misplaced scope on synthesized members.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-parameter.cpp`
Verifies DWARF5 template parameter metadata for defaulted type/value/template-template parameters, including C++17 `bool` representation changes and C++20 floating/pointer NTTPs. Important symbols are `foo`, `baz`, `nttp`, locals `f1`/`f2`/`b1`/`b2`, and the `defaulted: true` bits; this guards correct rendering of canonical/defaulted template arguments.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-partial-specialization.cpp`
Checks debug naming and template-parameter emission for a partial specialization `__pointer_type1<_Tp,_Dp,false>` referenced through `__pointer_type2` and `unique_ptr`. The key risk is losing the boolean non-type argument or misnaming the specialized form.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-quals.cpp`
Confirms template member function parameter types preserve nested qualifiers: `const char *` and `const basic_string<char>&` inside `basic_string<_CharT>::assign`. It is a compact template-type spelling test that also checks scope/line attribution of the member function.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-recursive.cpp`
Smoke test for recursive template/inheritance patterns (`foo<void>`, `bar`, `filters`) that previously crashed debug emission. No semantic assertions beyond successful output; its integration role is stability against recursive type graphs.

## `sources/llvm-project/clang/test/DebugInfo/CXX/template.cpp`
Large template debug-info suite for type, value, member-pointer, function-pointer, parameter-pack, class-NTTP, inline-namespace, reference-NTTP, default-argument, and raw-function-qualifier cases. It heavily exercises `DITemplateTypeParameter`, `DITemplateValueParameter`, parameter packs, member-pointer encoding, and pretty names; the main study note is that each declaration (`tci`, `tcn`, `nn`, `ClassTemplateArgObj`, namespace-specific instantiations) isolates a distinct template-argument encoding path.

## `sources/llvm-project/clang/test/DebugInfo/CXX/this.cpp`
Asm-level check that a `const` member function produces `DW_TAG_const_type` for the implicit object type. It is a minimal validation of `this` qualification in final debug output.

## `sources/llvm-project/clang/test/DebugInfo/CXX/thunk-msabi.cpp`
Verifies an MS ABI constructor thunk with a default argument allocation gets a distinct artificial `DISubprogram` and line-0 call-site location on the delegated ctor call. This is compiler-generated helper coverage, where missing locations are common.

## `sources/llvm-project/clang/test/DebugInfo/CXX/thunk.cpp`
Comprehensive thunk-flag test for MS and Itanium ABIs across multiple inheritance, covariant returns, visibility, anonymous namespaces, large return objects, virtual bases, member-function pointers, and explicit Itanium this-adjustor thunks. The invariant is that thunk `DISubprogram`s carry `DIFlagThunk` (and often `DIFlagArtificial`) plus valid locations; this file is central for ABI-generated function debug metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/trivial_abi.cpp`
Checks debug declaration placement for a `trivial_abi` return-by-value type: the user variable should be declared on `%retval`, not the NRVO flag slot. It integrates ABI lowering of “trivial ABI” returns with user-variable location modeling.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ubsan-check-debuglocs.cpp`
Ensures UBSan-generated null/type-mismatch handler calls retain `!dbg` locations. It is sanitizer instrumentation coverage, important because compiler-inserted checks often bypass normal source-location plumbing.

## `sources/llvm-project/clang/test/DebugInfo/CXX/union-template.cpp`
Verifies a template union specialization `Value<float>` records its template parameter list in debug info. This is a targeted guard that union types participate in template metadata the same way structs/classes do.

## `sources/llvm-project/clang/test/DebugInfo/CXX/union.cpp`
Checks union debug info basics: type size/line, no stray offset, and member functions plus constructor entries. It is a compact regression test for C++ unions with methods.

## `sources/llvm-project/clang/test/DebugInfo/CXX/use-after-free.cpp`
Massive pathological-template smoke test assembled from many nested templates, inheritance patterns, and gtest-like constructs; the only requirement is that limited debug emission does not crash. Its integration role is lifetime/stability coverage during complicated template instantiation and re-entrant type completion.

## `sources/llvm-project/clang/test/DebugInfo/CXX/uuid.cpp`
Tests GUID-valued template arguments produced by `__uuidof`, both pointer and reference forms, under MS and non-MS targets. It is relevant to ABI/binary-tooling because the values reference synthesized `_GUID_...` globals; risk is wrong type wrapping (`const`, pointer/reference) or mangled template identity.

## `sources/llvm-project/clang/test/DebugInfo/CXX/var-template-partial-spec.cpp`
Regression test for partial specialization of a variable template inside `B`, mainly ensuring class debug info still emits a sane empty element list. It is a stability case around variable-template partial specialization semantics.

## `sources/llvm-project/clang/test/DebugInfo/CXX/var-template-partial.cpp`
Checks that an instantiated variable template from a partial specialization (`is_same_v<int,int>`) still reports template parameters using the primary template’s parameter names (`LHS`, `RHS`). This guards canonical-parameter naming in debug metadata for specialized variable templates.

## `sources/llvm-project/clang/test/DebugInfo/CXX/varargs.cpp`
Validates variadic debug function types for a free function, a member function, and a function pointer local, using a trailing `null` in `DISubroutineType.types` to encode varargs. It is a direct type-encoding test for C++ varargs signatures.

## `sources/llvm-project/clang/test/DebugInfo/CXX/variadic-template-alias.cpp`
Checks `-gtemplate-alias` on a variadic alias template `A<5,int> = X<int,5>`, especially the parameter-pack representation in `extraData`. It complements `template-alias.cpp` by covering pack-valued alias metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/verbose-trap.cpp`
Tests `__builtin_verbose_trap` lowering: trap helpers become artificial `DISubprogram`s named from category/message, actual `llvm.trap` calls carry line-0 locations within those helpers, and user sites see `inlinedAt` links. It integrates frontend builtin expansion with debug inlining metadata and is relevant for postmortem tooling that interprets trap frames.

## `sources/llvm-project/clang/test/DebugInfo/CXX/versioned-language.cpp`
Verifies DWARF v6-style `sourceLanguageName`/`sourceLanguageVersion` emission for C++98 through C++2c, while DWARF5 omits those fields. This is compile-unit metadata policy coverage, useful for tracking language-version encoding changes independently of legacy `DW_LANG_*` behavior.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vla.cpp`
Checks debug representation of VLAs and pointers to arrays-of-unknown-bound: unsized subranges use `count: -1`, and local VLA extents are materialized via artificial locals like `__vla_expr0`. It is a good study case for how runtime array bounds are threaded into debug metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-external.cpp`
Cross-target/optimization test for when vtables and synthetic `__clang_vtable` members are emitted for classes with inline functions, non-inline functions, or only declarations, under visible vs hidden destructor definitions. It is highly binary-tooling relevant because it checks global symbol linkage (`external`, `available_externally`, COMDAT) and matching `DIGlobalVariable`/class-member metadata; the main risk is emitting debug vtable members when the backing vtable symbol is absent or vice versa.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-holder-self-reference.cpp`
Regression test for a former crash involving self-referencing `vtableHolder` on a local class `B : virtual V`. The expected self-reference is deliberate; the file’s role is stability of recursive metadata graphs.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-diamond.cpp`
Checks vtable globals and synthetic `__clang_vtable` static members for a diamond-like multiple inheritance shape (`CBase`, `CLeft`, `CRight`, `CDerived`). This integrates class hierarchy layout with per-type debug globals, and the main study point is that every participating class gets its own `__clang_vtable` metadata member.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-multiple.cpp`
Same `__clang_vtable`/vtable emission pattern as above, but for plain multiple inheritance without virtual bases (`CBaseOne`, `CBaseTwo`, `CDerived`). It isolates the non-virtual multiple-inheritance case so layout complexity does not mask debug-member ownership issues.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-simple-main.cpp`
Multi-TU/LTO-style test built by compiling the same source under `BASE_CODE`, `DERIVED_CODE`, and `MAIN_CODE`, then linking bitcode and checking vtable plus `__clang_vtable` debug members survive composition. It is especially integration-heavy because it spans separate compilation, optional file-scope symbols, and `llvm-link`; risk is duplicate/missing synthetic vtable members after linking.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-simple.cpp`
Single-TU baseline for `__clang_vtable` emission on a simple base/derived pair with inline virtuals. It establishes the expected per-class vtable global + debug member pattern that the more complex inheritance tests elaborate on.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-inheritance-virtual.cpp`
Virtual-inheritance counterpart to the simple and multiple-inheritance tests, validating vtable globals and `__clang_vtable` synthetic members for `CBase`, `CLeft`, `CRight`, and `CDerived`. The risk area is that virtual inheritance adds more complex vtable layout but should not change debug-member ownership semantics.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-optzn.cpp`
Checks that the old “emit full class debug info only in the module owning the vtable” optimization is disabled by default on Darwin and FreeBSD, so member `lost` is still present. This is a platform-policy guard more than a type-layout test.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-template-instantiation.cpp`
Template-class counterpart to `vtable-external.cpp`, testing implicit instantiation, explicit instantiation, and `extern template` for `CTemplate<void>` across optimization levels and platforms. It is important binary/debug integration coverage because vtable linkage class (`linkonce_odr`, `weak_odr`, `external`, `available_externally`) must match whether the synthetic `__clang_vtable` debug member exists.

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable.cpp`
Pure smoke test for generating debug info for a class with 300 virtual methods and a global instance, marked XFAIL for MSVC-like targets. Its role is stress-testing large vtable/type emission, not checking specific metadata content.

## `sources/llvm-project/clang/test/DebugInfo/CXX/wchar.cpp`
Minimal check that `wchar_t` is emitted as a basic type in debug info. It is a scalar-type spelling sanity test.

## `sources/llvm-project/clang/test/DebugInfo/CXX/windows-dtor.cpp`
Verifies a Windows vector deleting destructor thunk for `AB<int>` gets a line-0 `DILocation` in line-tables/directives-only modes. This is another compiler-generated thunk annotation test, specifically for templated multiple-inheritance destructors.

## `sources/llvm-project/clang/test/DebugInfo/CXX/zero-length-arrays.cpp`
Checks zero-length array members are represented as unsized arrays with `DISubrange(count: -1)` and no fixed `size`. It is layout/debug convergence coverage for a GNU extension-like construct.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2007-05-11-str-const.c`
Very small smoke test ensuring limited debug info handles a `static const unsigned char[]` string initializer alongside another static array. No `FileCheck` assertions means its value is non-crash coverage for old debug-info codepaths around const arrays.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2009-03-13-dbg.c`
Minimal “emit debug info for a trivial function” smoke test. It serves as a baseline sanity check that debug generation succeeds at all.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2009-04-23-dbg.c`
Exercises preprocessor/`#line` handling with repeated header inclusion and built-in command-line file markers, then a simple `main` using `bar`. It is an old source-manager/debug-file table stability test.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2009-07-31-DbgDeclare.c`
Simple local-variable emission smoke test: a local `i` is initialized and updated, forcing `dbg.declare`/location traffic. It covers basic local debug variable generation.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-01-14-FnType-DebugInfo.c`
Smoke test for function-pointer typedef debug info involving an incomplete `struct sigcontext`. It guards against crashes or malformed function-type metadata with incomplete pointee parameter types.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-01-18-Inlined-Debug.c`
Checks that always-inlined static inline functions can still participate in debug emission without failing. This is an early regression guard for inline debug info handling.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-02-10-PointerName.c`
Verifies pointer types are emitted as anonymous pointer types, not with a spurious pointee name string like `"char"`. It is a small formatting/styling check on type metadata.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-02-15-DbgStaticVar.c`
Checks a function-local `static` variable `b` has intentionally empty linkage name metadata. This is relevant because static locals are globally allocated but should not pretend to have a user-visible external linkage name.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-02-16-DbgScopes.c`
Counts lexical scopes produced for nested `if`/`else` structure. It is a basic block-structure test ensuring Clang creates a reasonable number of `DILexicalBlock`s for nested control flow.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-03-5-LexicalScope.c`
Similar to the previous file but focused on a simple `if/else` each declaring a same-named local `j`. The study point is that both branches should get distinct lexical blocks.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-07-08-DeclDebugLineNo.c`
Verifies `dbg.declare` locations for locals `l` and `p` carry their actual declaration lines. It is a direct source-line attribution test for local variable declarations.

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-08-10-DbgConstant.c`
Checks a `static const unsigned int` used in code is emitted as a global variable expression with `DW_OP_constu`/`DW_OP_stack_value`. This covers constant-value modeling rather than address-based variable location.

## `sources/llvm-project/clang/test/DebugInfo/Generic/257-args.c`
Regression test for handling very large argument indices, specifically that arguments 255, 256, and 257 still get correct `DILocalVariable(arg: N)` metadata. It guards against off-by-one or storage-width limits in arg numbering.

## `sources/llvm-project/clang/test/DebugInfo/Generic/Inputs/debug-info-embed-source.c`
Tiny helper source used by other tests that need a trivial C translation unit. It has no assertions itself; its role is as stable source content for debug-source embedding scenarios.

## `sources/llvm-project/clang/test/DebugInfo/Generic/Inputs/debug-info-file-checksum-line.cpp`
Helper input with two `#line` remapped functions after an ordinary function, likely used to validate file checksum/path handling under remapped lines. The visible study point is that it separates normal and remapped file/line regions.

## `sources/llvm-project/clang/test/DebugInfo/Generic/Inputs/debug-info-file-checksum-pre.cpp`
Preprocessed-style helper input with Windows-like paths and header switches via `#line`, used to stress path normalization and checksum/file-table behavior. It is binary/debug-source tooling relevant because case/path spelling differs across directives.

## `sources/llvm-project/clang/test/DebugInfo/Generic/Inputs/debug-info-file-checksum.c`
Minimal helper C source containing a single function, used where a stable file checksum/contents baseline is needed.

## `sources/llvm-project/clang/test/DebugInfo/Generic/Inputs/debug-info-macro.h`
Helper header defining and undefining macro `A` under different feature macros. It likely supports macro-debug-info tests by giving predictable line numbers for define/undef events.

## `sources/llvm-project/clang/test/DebugInfo/Generic/Inputs/debug-info-slash.cpp`
Helper source that includes `debug-info-slash.h` and calls `a()`. Its likely role is checking slash/path rendering in debug names built from included templates/lambdas.

## `sources/llvm-project/clang/test/DebugInfo/Generic/Inputs/debug-info-slash.h`
Helper header defining a templated function and a lambda-based call site inside `a()`. It provides a stable lambda/template name source for path-formatting or source-location tests.

## `sources/llvm-project/clang/test/DebugInfo/Generic/Inputs/stdio.h`
Small helper header with `vfprintf`/`vprintf` declarations and an inline `vprintf` definition. It is used to supply libc-like declarations in tests without depending on system headers.

## `sources/llvm-project/clang/test/DebugInfo/Generic/abspath.c`
Tests `DIFile` filename/directory splitting under absolute inputs and `-fdebug-compilation-dir`, ensuring absolute file names can stay in `filename` and in-tree relative cases keep a proper `directory`. It is a source-path canonicalization test important for reproducible and debugger-friendly file tables.

## `sources/llvm-project/clang/test/DebugInfo/Generic/alias-pointer.c`
Checks an alias declaration `t` to array `s` is represented as a `DIImportedEntity` on Windows MSVC-targeted IR. It is an alias/debug binding test focused on pointer-containing aggregate globals.

## `sources/llvm-project/clang/test/DebugInfo/Generic/alias.c`
Exercises recursive/global aliases: `__global_alias`, `global_alias_2`, and `__global_alias_2_alias` should become chains of `DIImportedEntity` nodes pointing back to the real globals. The risk is flattening or losing alias indirection in debug metadata.

## `sources/llvm-project/clang/test/DebugInfo/Generic/amdgpu-barrier-type-debug-info.c`
Checks AMDGPU builtin type `__amdgpu_named_workgroup_barrier_t` is described as a named basic type with 128-bit unsigned encoding. It is target-specific type coverage for GPU builtin debug info.

## `sources/llvm-project/clang/test/DebugInfo/Generic/amdgpu-buffer-rsrc-type-debug-info.c`
Checks AMDGPU builtin resource type `__amdgpu_buffer_rsrc_t` is emitted as a forward-declared struct type. This is another target-specific builtin-type representation test.

## `sources/llvm-project/clang/test/DebugInfo/Generic/args.c`
Simple function-type test ensuring `DISubroutineType.types` contains return and three parameter entries for `somefunc`. It is baseline argument type-list coverage.

## `sources/llvm-project/clang/test/DebugInfo/Generic/artificial.c`
Verifies an inline function declared `__attribute__((artificial))` carries `DIFlagArtificial` in its `DISubprogram`. This maps a source attribute directly into debug metadata.

## `sources/llvm-project/clang/test/DebugInfo/Generic/atomic.c`
Checks `_Atomic const int` debug info nesting order: global variable type should be `const(atomic(int))`. It is a scalar-type composition test for C11 atomics.

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-func-ptr.c`
Tests BTF type-tag annotations on a function pointer member `f`, expecting tags to attach to the pointer type metadata. This is debug/BTF-annotation integration rather than traditional DWARF semantics.

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-similar-type.c`
Checks that similar-looking pointer fields `a` and `b` retain distinct ordered BTF tag lists (`tag1/tag3` vs `tag2/tag4`). It guards annotation preservation and non-merging of otherwise structurally similar types.

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-typedef-field.c`
Exercises BTF tags through nested typedefs and multi-level pointers in struct field `a` and function-pointer typedef field `b`. The study note is that annotations sit on the specific pointer layers, not on the underlying typedef name alone.

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-var.c`
Verifies BTF type tags on a deeply qualified multi-level global pointer `g`, with distinct tag sets on each pointer level plus `const`/`volatile` layering. This is a strong regression test for preserving annotation placement through derived-type stacks.

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-counted-by-debug-info.c`
Checks that a flexible array member marked `__counted_by` still appears as an unsized array (`DISubrange(count: -1)`) in debug info. It is a good reminder that `counted_by` affects semantics/tooling, but not the fundamental debug array bound encoding here.

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-nodebug.c`
Tests C `nodebug` at function scope: `t1` should contain no `llvm.dbg.*`, no `!dbg`, and no `DISubprogram`, while ordinary `t2` should. It is the straight C analogue of the C++ `nodebug` behavior tests.

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-nodebug2.c`
Regression test for a prior crash involving optimized `nodebug` functions; `use()` should retain normal debug info while `t1()` has none and no invalid metadata attachments. This specifically guards consistency of definition metadata under optimization.

## `sources/llvm-project/clang/test/DebugInfo/Generic/attributed-stmt.c`
Checks loop line attribution when the loop carries a statement attribute (`#pragma nounroll`). The important integration point is that attributed statements still propagate the user source line to branches and loop metadata.

## `sources/llvm-project/clang/test/DebugInfo/Generic/bit-int.c`
Verifies `_BitInt` and `unsigned _BitInt` debug types include both storage size and actual bit width (`dataSize`). It is target-independent fundamental-type coverage for newer integer extensions.
