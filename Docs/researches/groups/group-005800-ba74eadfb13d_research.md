## `sources/llvm-project/clang/test/CoverageMapping/mcdc-logical-stmt-ids.cpp`
Purpose: regress MC/DC coverage mapping for nested `if` chains using pure `&&`, pure `||`, and mixed boolean forms. Key symbols are `func_if_and`, `func_if_or`, `func_if_mix` plus dense `CHECK` expectations for decision/branch IDs under `-fcoverage-mcdc -dump-coverage-mapping`; integration is with Clang’s coverage-mapping builder and short-circuit modeling. Risks/study: ID numbering and source ranges are brittle, especially where reused subexpressions and mixed operators affect counter threading.

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-nested-expr.cpp`
Purpose: verifies MC/DC support for nested boolean expressions inside calls, ternaries, builtin wrappers, and logical negation. Important cases are `func_split_nest`, `func_condop`, `func_expect`, `func_lnot`; dependencies are `clang_cc1`, `FileCheck`, `__builtin_expect`, and an external `bar(bool)`. Study note: this file is about when the mapper splits nested boolean regions versus treating wrappers as parentheses, with warning suppression implicitly validated by `CHECK-NOT`.

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-scratch-space.c`
Purpose: checks MC/DC mapping when expressions are formed through builtin macros and token-pasting macros that force scratch-space/source-location remapping. Key config is `-std=c99 -fcoverage-mcdc`; symbols `PRE`, `POST`, `pre_foo`, `bar_post` drive `Expansion` and cross-file `Branch` checks. Risk: macro expansion file indices and location plumbing are fragile, so this is mostly guarding source-manager integration rather than boolean semantics alone.

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-system-headers.cpp`
Purpose: validates MC/DC behavior for macros defined in a self-included synthetic system header, with and without `-mllvm -system-headers-coverage`. Important symbols are `CONST`, `EXPR1`, `EXPR2`, `func0/1/2`, and the `W_SYS`/`X_SYS` check-prefix split; integration is with system-header filtering in coverage mapping. Study note: the file demonstrates how expansion regions collapse back to user-file branches when system-header coverage is disabled.

## `sources/llvm-project/clang/test/CoverageMapping/md.cpp`
Purpose: coverage-mapping regression for macro-generated `switch` cases and macro-built boolean return expressions. Key symbols are enum `MD`, macro `HANDLE_MD`, included `Inputs/md.def`, and `BREAK`; integration role is ensuring regions survive preprocessor-driven duplication in both statement and expression contexts. Risk: line-sensitive `#include` expansions make this sensitive to formatting or `md.def` edits.

## `sources/llvm-project/clang/test/CoverageMapping/moremacros.c`
Purpose: tests coverage regions through brace-like macros `LBRAC`/`RBRAC`, including mixed real/macro braces and expansion-file accounting. Important outputs are `Branch`, `Gap`, and `Expansion` regions in `main`; dependencies are `clang_cc1` with `-main-file-name macro-expansion.c` and `FileCheck`. Study note: this is mostly about structural region boundaries after macro substitution, not control-flow correctness.

## `sources/llvm-project/clang/test/CoverageMapping/nestedclass.cpp`
Purpose: ensures nested and doubly nested class methods each get proper file regions in coverage mapping. Key symbols are `Test::emitTest`, `Test2::emitTest2`, `Test3::emitTest3`; integration is with method emission across nested type scopes. Risk is low semantically; the test mostly guards symbol-to-region association and indentation/line tracking.

## `sources/llvm-project/clang/test/CoverageMapping/openmp.c`
Purpose: validates coverage mapping for an outlined OpenMP `parallel for` function. Key dependency is `-fopenmp`; the single `foo` loop is checked via emitted `.omp_outlined` mapping fragments. Study note: this is specifically about region attribution inside compiler-generated helper functions for OpenMP lowering.

## `sources/llvm-project/clang/test/CoverageMapping/pr32679.cpp`
Purpose: regression for dependent-context template specializations so only instantiated members get coverage mapping. Key symbols are `CreateSpecialization<T,0>::f1/f2`, dual ABI RUN lines, and `implicit-check-not=f2`; integration is with template instantiation and mangling differences under MS ABI vs Itanium. Risk: easy to regress if coverage emission starts walking uninstantiated dependent functions.

## `sources/llvm-project/clang/test/CoverageMapping/preprocessor.c`
Purpose: checks `Skipped` coverage regions for inactive preprocessor blocks, including line-spliced directives. Key symbols are `#ifdef`, `#if 0`, `#elif`, `#else`, escaped-newline directives, and `func`/`main`; integration is with the preprocessor’s skipped-range reporting into coverage maps. Study note: source-location normalization across continued directives is the fragile part.

## `sources/llvm-project/clang/test/CoverageMapping/return.c`
Purpose: verifies gap/file/branch regions around `return` statements in straight-line code, loops, nested `if`s, and early exits. Important symbols are `func`, `func2`, `func3`; dependencies are coverage dumping and careful counter algebra in `CHECK`. Risk/study: this is a good reference for how unreachable tails and post-return residual regions are represented in Clang’s mapping model.

## `sources/llvm-project/clang/test/CoverageMapping/single-byte-counters.cpp`
Purpose: exercises coverage mapping when `-mllvm -enable-single-byte-coverage=true` is used, across many control-flow constructs. Key symbols are the `test*` functions and reusable `[[C..]]` FileCheck vars for counter math; integration role is validating that compact counters still produce correct region algebra. Risk: high brittleness because every branch/gap formula is explicit.

## `sources/llvm-project/clang/test/CoverageMapping/statement-expression.c`
Purpose: crash-only regression for GNU statement expressions used inside aggregate initializers where `break`/`goto` precede implicit initializers. Key symbols are `f1`, `f2`, struct `Foo`, labels, and comments referencing PR #89564; there are no `CHECK` patterns because successful compilation is the assertion. Study note: the integration point is deferred-region termination inside initializer codegen.

## `sources/llvm-project/clang/test/CoverageMapping/strong_order.cpp`
Purpose: crash regression for C++23 `<=>` with mocked `std::strong_ordering` and deleted `operator==`. Key symbols are `strong_ordering`, `MyStruct`, and `foo`; dependency is `-std=c++23`. Risk/study: this guards coverage mapping over synthesized comparison operators and unspecified-parameter overload patterns, not emitted mapping text.

## `sources/llvm-project/clang/test/CoverageMapping/switch.cpp`
Purpose: broad regression suite for switch-statement coverage mapping, including returns, empty bodies, fallthrough, declarations in conditions, noreturn callees, and missing-return edge cases. Key symbols are `foo`, `bar`, `baz`, `main`, `pr44011`, `fallthrough`, `noret`; integration is deep in switch-region formation and branch counter composition. Study note: this is one of the richer references for how case labels accumulate counters and gaps.

## `sources/llvm-project/clang/test/CoverageMapping/switchmacro.c`
Purpose: tests switch coverage through macros that wrap statements, emit `case` labels, or partially form switch syntax. Key symbols are `FOO`, `START`, `END`, `START2`, functions `foo/bar/baz`; integration role is preventing crashes and wrong region nesting when macro expansions cross switch boundaries. Risk: macro-expansion regions and fallthrough accounting are easy to break.

## `sources/llvm-project/clang/test/CoverageMapping/system_macro.cpp`
Purpose: validates coverage behavior for macros and templates defined in a system-header self-include, with system-header coverage toggled on/off. Important symbols are `Func`, `SomeType`, `SysTmpl`, `doSomething`, `main`, and `LL_W_SYS`/`LL_WOSYS` IR checks for profile globals. Study note: this combines source-level mapping assertions with IR instrumentation presence/absence.

## `sources/llvm-project/clang/test/CoverageMapping/system_macro_switch.cpp`
Purpose: crash/regression test for `case` labels produced by a user macro included from an `-isystem` header. Key symbols are `GENERIC`, `MID`, `types.def`, and the generated `foo`; integration is coverage mapping plus file-map hygiene across system-header macro expansions. Risk: file-index leakage is explicitly guarded by `CHECK-NOT` on extra `Expansion`/`File` entries.

## `sources/llvm-project/clang/test/CoverageMapping/templates.cpp`
Purpose: confirms coverage mapping for instantiated function templates and a structural-value non-type template crash case. Key symbols are `func<T>`, `unused<T>`, `tpl_fn<arr>()`, and `tpl_fn<&arr[1]>()`; integration is template instantiation-driven coverage emission. Study note: only instantiated `func<int>`/`func<bool>` should matter for mapping, while the structural-value namespace is primarily a no-crash guard.

## `sources/llvm-project/clang/test/CoverageMapping/terminate-statements.cpp`
Purpose: exhaustive regression for deferred/gap-region completion after terminators (`return`, `break`, `continue`, `throw`, `goto`, noreturn calls, statement expressions). Key symbols are `f1`–`f16`, macro wrappers `IF`/`STMT`, included helper header, and multiple named edge-case functions. Integration role: this is a stress test for coverage’s deferred-region flushing algorithm; study here if gaps after terminators are under investigation.

## `sources/llvm-project/clang/test/CoverageMapping/test.c`
Purpose: baseline coverage-mapping sanity test for loops, `if`, empty functions, and static unused functions. Key symbols are `main`, `foo`, `bar`, `static_func`, `func`; dependencies are only core coverage flags. Study note: `static void func(void) { }` being mapped with counter `0` captures unused-function behavior.

## `sources/llvm-project/clang/test/CoverageMapping/trycatch.cpp`
Purpose: validates coverage regions for throwing paths and multiple catch clauses under C++ exceptions. Key symbols are `Error`, `ImportantError`, `Warning`, `func`, `main`; dependency is `-fexceptions -fcxx-exceptions`. Risk: exception edges and post-throw gaps are fragile, so this guards both throwing branches and handler region starts.

## `sources/llvm-project/clang/test/CoverageMapping/trymacro.cpp`
Purpose: checks try/catch coverage mapping when `try`, `catch`, and `return` are introduced through macros, including nested macro-expanded try blocks. Important symbols are `RETURN_BLOCK`, `TRY`, `CATCH`, `TRY2`, `TRY3`, `TRY4`, and `fn1`–`fn5`; integration is source-location attribution across EH syntax assembled by macros. Study note: cross-file `Expansion` DAG checks are the hard part here.

## `sources/llvm-project/clang/test/CoverageMapping/unreachable-macro.c`
Purpose: ensures macros following unreachable code still get sane zero-count expansion regions and do not crash the mapper. Key symbol is `WHILE` used after an early `return`; integration is unreachable-region handling during macro expansion mapping. Risk: even dead macro bodies still produce internal branch/file entries, so zeroed counter propagation is what matters.

## `sources/llvm-project/clang/test/CoverageMapping/unused_function.cpp`
Purpose: validates mapping for unused inline functions whose bodies/scopes are formed directly or through macros/includes. Key symbols are `f0`–`f6`, `START_SCOPE`, `END_SCOPE`, and included scope-only headers; integration is function extent computation without runtime execution. Study note: this is mainly about source range endpoints when scopes open/close outside normal lexical braces.

## `sources/llvm-project/clang/test/CoverageMapping/unused_function_no_runtime_hook.cpp`
Purpose: IR-level regression that an unused static function under Fuchsia coverage generation does not force `@__llvm_profile_runtime`. Key symbol is `f0`; dependency is full driver invocation with `-fprofile-instr-generate -fcoverage-mapping`. Integration role: guards runtime-hook linkage policy, not source mapping.

## `sources/llvm-project/clang/test/CoverageMapping/unused_names.c`
Purpose: checks profile name emission for used vs uninstantiated/unused functions, including a system-header inline. Key symbols are `foo`, `bar`, `baz`, `qux`, self-include via `IS_SYSHEADER`, and `@__llvm_prf_nm`; integration is profile-data symbol generation rather than dumped mapping. Risk/study: useful if name-section bloat or system-header instrumentation regressions appear.

## `sources/llvm-project/clang/test/CoverageMapping/while.c`
Purpose: small regression for `while` loop coverage regions in single-line and line-broken forms. Key symbol is `main`; integration is basic loop branch/file/gap placement. Study note: line breaks between `while` and condition are explicitly covered, so this is source-range sensitive.

## `sources/llvm-project/clang/test/DebugInfo/AArch64/sve-vector-types.c`
Purpose: verifies DWARF debug metadata for AArch64 SVE builtin vector typedefs and scalable element counts. Key symbols are local variables of `__SV*` types and `CHECK-DAG` metadata nodes like `!DICompositeType`, `!DISubrange`, `bitStride`; dependency is `-target-feature +sve`. Study note: this is ABI-relevant debug typing for scalable vectors, especially the `DW_OP_bregx 46`-based scalable bounds.

## `sources/llvm-project/clang/test/DebugInfo/AArch64/sve-vectorx2-types.c`
Purpose: same debug-info verification for tuple-like SVE x2 vector types (`__clang_sv* x2_t`). Important symbols are the local x2 variables and expected scalable subrange multipliers; integration is Clang’s AArch64 debug type builder. Risk: tuple arity changes affect upper-bound expressions, so the explicit constants are the regression target.

## `sources/llvm-project/clang/test/DebugInfo/AArch64/sve-vectorx3-types.c`
Purpose: extends the AArch64 SVE debug-type checks to x3 tuple forms. Key symbols are `__clang_sv* x3_t` locals and corresponding `!DISubrange` scalable counts; integration role is ensuring DWARF array/vector metadata scales with tuple length. Study note: compare with x2/x4 files to understand how Clang encodes tuple multiplicity.

## `sources/llvm-project/clang/test/DebugInfo/AArch64/sve-vectorx4-types.c`
Purpose: verifies debug metadata for SVE x4 tuple vector types. Important symbols are the `__clang_sv* x4_t` locals and their expected `upperBound` formulas; dependency is again AArch64 SVE-enabled `clang_cc1`. Risk: because all checks are metadata-only, any backend naming/layout tweak will surface immediately.

## `sources/llvm-project/clang/test/DebugInfo/AArch64/types.c`
Purpose: checks that AArch64-specific `__mfp8` gets a proper typedef/basic-type debug description when `-fp8` is disabled. Key symbol is local `__mfp8 mfp8`; integration is target-specific builtin type registration into debug info. Study note: this is a narrow ABI/debug-typing regression.

## `sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/assignment-tracking.cpp`
Purpose: core regression suite for emitting assignment-tracking metadata/intrinsics in IR when forced on. Important symbols are `#dbg_assign`, `!DIAssignID`, functions like `zeroInit`, `memcpyInit`, `setField`, `sharedAlloca`, and the local-variable metadata anchors; integration is Clang IRGen feeding LLVM assignment tracking. Risk/study: this file is the best source here for how stores, memcpys, fragments, and shared allocas are annotated.

## `sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/flag.cpp`
Purpose: tests enable/disable policy for `-fexperimental-assignment-tracking` across optimization level, LTO mode, debugger tuning, and `forced` override. Key configuration is the many RUN lines and module-flag check for `"debug-info-assignment-tracking"`. Integration role: policy gating rather than intrinsic shape.

## `sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/memcpy-fragment.cpp`
Purpose: checks fragment-sized `dbg.assign` metadata for partial `memcpy` writes into structs. Key cases are `fragmentWhole`, `fragmentWholeToPartial`, `fragmentPartialToWhole`; dependencies are forced assignment tracking and `DW_OP_LLVM_fragment` expressions. Study note: this file is specifically about mapping byte ranges of memcpy destinations back to debug fragments.

## `sources/llvm-project/clang/test/DebugInfo/AssignmentTracking/nested-scope.cpp`
Purpose: ensures `dbg.assign` carries a `!dbg` scope matching the lexical block of the variable it describes. Key symbols are `local`, the lexical block, and `CHECK-DAG` binding between `!DILocalVariable` scope and `!DILocation` scope. Integration is debug-scope propagation, not assignment semantics.

## `sources/llvm-project/clang/test/DebugInfo/BPF/attr-btf_tag-typedef.c`
Purpose: verifies BTF declaration-tag annotations on typedef debug metadata. Key symbols are `__tag1`, typedefs `__s` and `__u`, and the expected `annotations: !{!"btf_decl_tag","tag1"}` on `!DIDerivedType`. Integration role: BPF-oriented debug annotation emission.

## `sources/llvm-project/clang/test/DebugInfo/BPF/attr-btf_type_tag-func.c`
Purpose: checks BTF type-tag annotations on pointer layers in function return/parameter types, in both GNU-attribute and C++11 attribute spellings. Key symbol is `foo(int __tag1 * __tag2 *arg)` and nested pointer `!DIDerivedType` metadata. Risk/study: pointer-layer attribution order matters; this is guarding exact tag placement.

## `sources/llvm-project/clang/test/DebugInfo/BPF/bpf-attr-type-tag-atomic.c`
Purpose: validates interaction between BTF type tags and `_Atomic`/`volatile` wrappers in debug info. Key globals are `g1` and `g2`; integration is correct layering of `pointer -> volatile -> atomic -> basic` plus annotations. This is ABI-adjacent because the type-wrapper order is semantically meaningful for BPF consumers.

## `sources/llvm-project/clang/test/DebugInfo/BPF/bpf-debug-info-extern-func.c`
Purpose: ensures debug info is emitted for extern functions referenced only via global initializer addresses, because BPF/BTF linkers expect every symbol to have type info. Key symbols are `extern void fn(void);` and `void (*pfn)(void)=&fn;`. Integration role: symbol reachability into debug emission.

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtin-preserve-access-index-nonptr.c`
Purpose: checks debug metadata attached to `llvm.preserve.*.access.index` intrinsics for non-pointer access chains like `arg->b[2]`. Key symbols are macro `_`, struct `s1`, and metadata nodes `!llvm.preserve.access.index`. Study note: this is about preserving structural access provenance for BPF CO-RE style consumers.

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-1.c`
Purpose: verifies `__builtin_preserve_field_info` lowering on struct and union fields, including bit-fields. Key symbols are macro `_`, `struct s1`, `union u1`, `unit1`, `unit2`, and the preserve-access plus `llvm.bpf.preserve.field.info` intrinsic chain. Integration is BPF relocation/debug provenance for field queries.

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-2.c`
Purpose: extends field-info preservation to nested aggregate access (`arg->s.a`, `arg->s.b`). Important symbols are `struct s1`, `struct s2`, and the repeated nested `llvm.preserve.struct.access.index` calls. Study note: this guards path composition across multiple preserve-access steps.

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-3.c`
Purpose: checks `__builtin_preserve_type_info` on structs, typedefs, and enums, both from values and null-pointer dereferences in unevaluated builtin contexts. Key symbols are `struct s`, typedef `__int`, enum `AA`, and `llvm.bpf.preserve.type.info`. Integration is BPF type-provenance emission tied to debug metadata nodes.

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-4.c`
Purpose: validates `__builtin_preserve_enum_value` constant-string encoding and metadata association for enum/typedef-enum values, including signed and large unsigned cases. Key symbols are enums `AA`, typedef `__BB`, globals `@0`..`@5`, and `llvm.bpf.preserve.enum.value`. Risk: textual `"NAME:VALUE"` encodings and signedness handling are explicit and brittle.

## `sources/llvm-project/clang/test/DebugInfo/CXX/2006-11-20-GlobalSymbols.cpp`
Purpose: regression that global symbol debug names respect explicit asm labels. Key symbol is `int foo __asm__("f\001oo");`; integration is debug-name emission matching backend symbol naming. Risk/study: escaped assembler-name handling is the point.

## `sources/llvm-project/clang/test/DebugInfo/CXX/2007-01-02-UnboundedArray.cpp`
Purpose: no-crash test for debug info with a struct containing a trailing unbounded array member. Key symbol is `struct Object { char buffer[]; };`. Integration is DWARF type emission for flexible-array-like C++ layouts.

## `sources/llvm-project/clang/test/DebugInfo/CXX/2009-03-17.cpp`
Purpose: no-crash regression for templates with function non-type parameters and member templates. Key symbols are `f`, `A<T1,T2,F>`, `g`, and `main`. Study note: this guards debug emission through nested template instantiation, not specific metadata text.

## `sources/llvm-project/clang/test/DebugInfo/CXX/2009-06-16-Crash.cpp`
Purpose: crash regression for template member declarations inside classes when emitting debug info. Key symbols are `K2Vector`, partial specialization `K2Vector<U*>`, and `ScriptInfoManager::ReplaceExistingElement`. Integration is avoiding debug-info walks over `TEMPLATE_DECL` members.

## `sources/llvm-project/clang/test/DebugInfo/CXX/2010-05-10-Var.cpp`
Purpose: regression around overloaded pointer-to-member conversions and debug info stability. Key symbols are inheritance chain `A/B/C/D`, overloads `f`/`g`, typedefs `pmfa/pmfb/pmfc`, and conversion operator carrier `X`. Study note: the source is about tricky semantic resolution; the debug test simply ensures it compiles with DI enabled.

## `sources/llvm-project/clang/test/DebugInfo/CXX/2010-05-12-PtrToMember.cpp`
Purpose: minimal check that pointer-to-member locals are emitted in debug info. Key symbols are `Foo`, global `foo`, local `int Foo::* pmi = &Foo::y;`, and the `DILocalVariable` presence check. Integration is local variable typing for member pointers.

## `sources/llvm-project/clang/test/DebugInfo/CXX/2010-06-21-LocalVarDbg.cpp`
Purpose: regression that local-variable metadata container names are not derived from invalid function names like destructors (`~A`). Key symbols are class `A::~A` and `foo`. Study note: it targets metadata naming hygiene, not user-visible type semantics.

## `sources/llvm-project/clang/test/DebugInfo/CXX/2010-07-23-DeclLoc.cpp`
Purpose: verifies that a template function declaration’s `DIFile` points at the original declaration file, not an instantiation/use site. Key symbol is `extract_dwarf_data_from_header` declared under `# 16 "decl_should_be_here.hpp"` and later used elsewhere. Integration role: preserving source provenance across complex template instantiation.

## `sources/llvm-project/clang/test/DebugInfo/CXX/GH193932.cpp`
Purpose: checks `-gtemplate-alias` emission for template aliases used as base classes. Key symbols are alias `B`, derived `C`, global `C<int> t1`, and the expected `DW_TAG_template_alias` node in the inheritance chain. Study note: this is about alias identity surviving into base-type debug metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/Inputs/class-limited.cpp`
Purpose: helper test source for limited-debug-info behavior around full definitions versus forward declarations. Key cases are namespaces `PR14467`, `test1`, `test2`, with struct `foo` sometimes required complete and sometimes only forward-declared. Integration is selective type completion under limited DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/PR20038.cpp`
Purpose: regression for destructor call locations inside comma/logical expressions. Key symbols are `struct C`, external `b`, and functions `fun1`/`fun2`; integration is attaching correct `!DILocation` to temporary destructor calls. Risk: evaluation-order lowering can easily shift these locations.

## `sources/llvm-project/clang/test/DebugInfo/CXX/access.cpp`
Purpose: verifies accessibility flags (`public/protected/private/static`) on debug metadata for methods, typedefs, members, nested types, and inheritance. Key symbols are classes `A/B/C/F/H/U`, multiple access sections, and `DIFlag*` checks. Study note: this is a comprehensive reference for how C++ access control maps to DWARF/CodeView-ish DI flags.

## `sources/llvm-project/clang/test/DebugInfo/CXX/aix-static-init.cpp`
Purpose: checks AIX/XCOFF debug info for compiler-generated global ctor/dtor/finalizer helpers. Key symbols are `__cxx_global_var_init`, `__dtor_v`, `__finalize_v`, `_GLOBAL__sub_I__`, `_GLOBAL__D_a`, plus zero-line vs source-line `DILocation` distinctions. Integration is ABI-specific global init lowering with artificial subprogram metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/alias.cpp`
Purpose: verifies debug names and source locations for template aliases and regular `using` aliases, including line-directive-influenced names and spacing in template spellings. Key symbols are `x::bar`, `narf`, `tv`, `v`, and globals `bi/bf/bz/n/tvp/vp`. Study note: alias naming fidelity, not codegen, is the target.

## `sources/llvm-project/clang/test/DebugInfo/CXX/all-calls-described.cpp`
Purpose: policy test for when `DIFlagAllCallsDescribed` should appear on subprograms under different DWARF versions, optimization levels, debugger tuning, and DI kinds. Key symbols are declarations `declaration1/2`, `struct1`, `force_irgen`, and many RUN configurations. Integration role: compiler-level feature gating for call-site debug info.

## `sources/llvm-project/clang/test/DebugInfo/CXX/anon-namespace.cpp`
Purpose: checks optional emission of `DIImportedEntity` for anonymous namespaces when `-dwarf-explicit-import` is enabled. Key symbols are anonymous-namespace globals `a`, `a1`, `a2`, and pointers `b/b1/b2`. Study note: namespace import metadata, not variable contents, is what matters.

## `sources/llvm-project/clang/test/DebugInfo/CXX/anon-union-vars.cpp`
Purpose: ensures anonymous-union members become distinct globals/locals in debug info, including nested anonymous union/struct members and template static unions. Key symbols are globals `c/d/a/b`, local union members `i/c`, and template `buildBytes`. Integration is artificial variable/member synthesis for anonymous aggregates.

## `sources/llvm-project/clang/test/DebugInfo/CXX/artificial-arg.cpp`
Purpose: checks that constructors carry an artificial object-pointer argument type in debug metadata. Key symbols are template `B<X>`, class `A`, and the constructor subroutine type with `DIFlagArtificial`. Integration role: member-function signature modeling in DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/atexit-stub.cpp`
Purpose: validates CodeView debug info for MSVC-style dynamic atexit destructor stubs emitted for local statics. Key symbols are template `c<B>`, function `d`, static local `f`, and the artificial subprogram name for the destructor helper. Risk: helper naming and line-0 location attachment are ABI/toolchain-specific.

## `sources/llvm-project/clang/test/DebugInfo/CXX/auto-return.cpp`
Purpose: checks that a member function with C++11 `auto` return type is represented with its deduced concrete return type in debug info, not literal `"auto"`. Key symbols are `myClass::findMax`, its declaration/definition linkage, and the `double` `DIBasicType`. Study note: declaration-definition pairing is part of the regression.

## `sources/llvm-project/clang/test/DebugInfo/CXX/block-invocation-linkage-name.cpp`
Purpose: verifies linkage naming for block invoke functions in Itanium ABI debug info. Key symbols are block-taking `g`, `f`, nested block bodies, and the expected `___Z1f..._block_invoke` `DISubprogram`. Integration is Block/closure lowering plus DI name mangling.

## `sources/llvm-project/clang/test/DebugInfo/CXX/blocks.cpp`
Purpose: ensures byref copy/dispose helper functions for captured C++ objects in blocks get debug subprogram entries even in low-info modes. Key symbols are `__block A a` and the helper linkage names `__Block_byref_object_copy_` / `__Block_byref_object_dispose_`. Study note: this is mostly about runtime-generated helper visibility in DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/bpf-structors.cpp`
Purpose: BPF-target regression that constructor-mode debug info still marks virtual destructors correctly. Key symbol is declaration of `Foo::~Foo` reached through derived `Bar`. Integration is BPF target + constructor DI mode interaction.

## `sources/llvm-project/clang/test/DebugInfo/CXX/byval.cpp`
Purpose: assembly-level regression that by-value parameters retain debug names, especially `missing_arg`. Key symbols are `DAG`, `EVT`, `VAL`, `get`, and the parameter `missing_arg`. Study note: this predates IR-centric checks and is mostly about parameter-presence in emitted debug records.

## `sources/llvm-project/clang/test/DebugInfo/CXX/calling-conventions.cpp`
Purpose: verifies calling-convention encodings in debug subroutine types on Windows/MSVC targets. Key symbols are `A::thiscallcc`, `cdeclcc`, `fastcallcc`, `stdcallcc`, `vectorcallcc`; integration is mapping frontend calling conventions to DWARF/CodeView `cc` values and object-pointer flags. Risk: ABI metadata mismatches here affect debugger interpretation.

## `sources/llvm-project/clang/test/DebugInfo/CXX/callsite-base.cpp`
Purpose: checks `!call_target` metadata on virtual calls for base-class methods under DWARF5, and absence of that metadata under DWARF4. Key symbols are `CBase::f1/f2/f3` and `bar`; integration is call-site debug info plus class/type completion. Study note: this file contrasts declaration-only, out-of-line, and inline virtuals.

## `sources/llvm-project/clang/test/DebugInfo/CXX/callsite-derived.cpp`
Purpose: validates `!call_target` on virtual calls through a derived object while ensuring static calls do not get it. Key symbols are `CBase::f1/f3`, `CDerived::f1`, overloads of `foo`, and `main`. Integration role: call-target selection for overridden virtual methods.

## `sources/llvm-project/clang/test/DebugInfo/CXX/callsite-edges.cpp`
Purpose: covers call-site debug-info edge cases: undefined virtual declarations, pure virtuals, and nested-class virtual methods. Key symbols are `CEmpty`, `CBase`, `CD0::CD1`, and functions `edge_a/b/c`. Study note: useful for understanding when declaration-only `DISubprogram`s are enough to annotate indirect call targets.

## `sources/llvm-project/clang/test/DebugInfo/CXX/char16.cpp`
Purpose: checks `char16_t` debug encoding is `DW_ATE_UTF`. Key symbol is global `char16_t char_a = u'h';`; integration is basic-type classification. Simple ABI/debug typing regression.

## `sources/llvm-project/clang/test/DebugInfo/CXX/class-nolimit.cpp`
Purpose: ensures standalone debug mode completes class definitions when a complete type is actually required, despite earlier forward references. Key symbols are `UnicodeString`, `UseCompleteType`, and namespaces `rdar14101097_1/_2`. Integration is type-completion policy under standalone DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/class-optzns.cpp`
Purpose: regression that available-externally vtables emitted for optimization do not force full class debug definitions. Key symbols are template `bar<int>`, dynamic class `foo`, and `_ZTV3foo = available_externally`. Study note: this is about keeping debug type emission tied to object-file ownership, not optimization artifacts.

## `sources/llvm-project/clang/test/DebugInfo/CXX/class.cpp`
Purpose: large mixed regression for class/struct/union debug info: forward declarations, virtual bases, vptr members, nested types, method declarations/definitions, anonymous namespace classes, and exception-mode destructor calls. Key symbols span `A`–`L`, `main`, `f1`, and multiple triple/std variations; integration is broad C++ DI generation. Study note: this is a foundational “many features at once” debug-info test.

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-display-name.cpp`
Purpose: verifies CodeView “display names” for free functions, methods, operators, templates, lambdas, and overloaded new/delete. Key symbols include `foo`, `OverloadedNewDelete`, `fn_tmpl`, alias-heavy template instantiations, and namespace `N`; integration is user-facing debugger naming on Windows. Risk: formatting of template names and operator spellings is deliberate and debugger-sensitive.

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-heapallocsite.cpp`
Purpose: checks `!heapallocsite` metadata on `new` expressions in normal calls, invokes, and default arguments under CodeView. Key symbols are `Foo`, `Bar`, globals `gv_foo/gv_bar`, functions `doit`, `useinvoke`, `foo`, `bar`. Study note: this ties heap allocation sites back to allocated type debug nodes.

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-injected-class.cpp`
Purpose: regression that injected-class names from templates do not pollute nested type/member debug records in CodeView. Key symbols are `A`, nested templates `B`/`C`, specialization `C<B<FunctionIdT>>`, and `A::m_fn1`. Integration is nested-type record construction on Windows.

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-nested-types.cpp`
Purpose: validates CodeView metadata for nested enums, typedefs, anonymous unions/structs, and named-but-unnamed-member aggregates within a class. Key symbol is `HasNested` and its many inner declarations plus global `f`. Study note: this is a precise reference for how CodeView names anonymous member types (`<unnamed-type-...>` identifiers).

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-nodebug.cpp`
Purpose: checks `__attribute__((nodebug))` suppresses typedef debug info inside a class under CodeView. Key symbols are macro `NODEBUG`, `t1::t2`, and local `v1`. Integration is nodebug filtering during type-member emission.

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-template-literal.cpp`
Purpose: verifies CodeView naming for literal-operator templates instantiated from UTF-8 string literals with non-ASCII code units. Key symbols are `operator""_x` and global `b = u8"... "_x`. Study note: the mangled template spelling must encode exact `char8_t` sequence values.

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-template-type.cpp`
Purpose: confirms non-type template args in CodeView names are canonicalized by value, so `foo<true>()` appears as `foo<1>`. Key symbol is `instantiate_foo`. Integration is debugger-facing template pretty-printing.

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-unnamed.cpp`
Purpose: contrasts DWARF vs CodeView naming/identifiers for unnamed local structs, lambdas, and named local structs. Key symbols are locals `one`, `two`, `three`, `four` inside `main`. Study note: Windows needs synthetic identifiers for forward-reference matching; DWARF does not.

## `sources/llvm-project/clang/test/DebugInfo/CXX/codeview-var-templates.cpp`
Purpose: regression that variable templates/static data member templates do not emit unwanted static-member debug info on MSVC. Key symbols are `TestImplicit::size_var`, `TestSpecialization::sdm`, `TestPartial::d`, and globals `gv1/gv2/c`. Integration role: suppressing template static-member bloat in CodeView.

## `sources/llvm-project/clang/test/DebugInfo/CXX/coff.cpp`
Purpose: ensures a minimal CodeView compile-unit record is emitted in COFF objects even when source-level debug info is otherwise absent. Key symbols are `main`, the IR `DICompileUnit(... emissionKind: NoDebug ...)`, and object-file `S_COMPILE3` checks. Integration is toolchain/object-format plumbing.

## `sources/llvm-project/clang/test/DebugInfo/CXX/composite-cc.cpp`
Purpose: checks DI flags for pass-by-value vs pass-by-reference classification based on triviality and `trivial_abi`. Key symbols are `RefDtor`, `RefCopy`, `Podlike`, `Pod`, `Complex`, `Marked`. Study note: this is about debug ABI classification, not C++ ABI lowering itself.

## `sources/llvm-project/clang/test/DebugInfo/CXX/composite-triviality-fwd-decl.cpp`
Purpose: verifies whether forward-declared composite types get `DIFlagNonTrivial` differs between C and C++. Key symbol is incomplete `struct Incomplete` referenced through a function pointer. Integration is language-mode-sensitive type-triviality tagging.

## `sources/llvm-project/clang/test/DebugInfo/CXX/composite-triviality.cpp`
Purpose: broad regression for `DIFlagNonTrivial` on composite types, combined with pass-by-value flags. Key symbols are `Explicit`, `Struct`, `Annotated`, `Union`, `Trivial*`, `NonTrivial*`, and global instances that force emission. Study note: useful for understanding Clang’s debug-only notion of triviality versus user-visible special members.

## `sources/llvm-project/clang/test/DebugInfo/CXX/context.cpp`
Purpose: regression that member variables do not leak into unrelated function context debug metadata. Key symbols are `locale::_M_add_reference`, `ios_base`, nested `Init`, and static `__ioinit`; `CHECK-NOT: _M_ios_locale` is the core assertion. Integration is context scoping in DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/cp-blocks-linetables.cpp`
Purpose: ensures line tables include block-cleanup calls like `_Block_object_dispose` in nested-block scenarios. Key symbols are the `__block` vars `x`/`y`, nested block literals, and `main`; dependency is `-fblocks`. Study note: cleanup edges need line attribution even when full variable/type DI is absent.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ctor-homing-flag.cpp`
Purpose: tests when `-fuse-ctor-homing` takes effect relative to debug-info kind. Key symbol is `struct A { A(); } TestA;` and the differing expectations for forward-declared vs full type metadata under `constructor`, `limited`, `standalone`, or no debug. Integration role: constructor-homing policy gating.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ctor-homing-local-type.cpp`
Purpose: regression for limited-debug-info replacement of a local type created in base vs complete constructors, ensuring retained nodes do not duplicate. Key symbols are template `k<d>`, local type `n` inside `l::l()`, and `C1/C2` constructor DISubprograms. Study note: this is subtle metadata ownership/lifetime handling.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ctor.cpp`
Purpose: very small constructor debug-info smoke test. Key symbols are `X::X(int)` and member assignment `value = v;`; integration is that constructor code carries debug locations. The active check is minimal because earlier detailed checks were disabled.

## `sources/llvm-project/clang/test/DebugInfo/CXX/ctor2.cpp`
Purpose: assembly-level regression that explicit constructors are marked appropriately in emitted debug info/asm. Key symbol is `explicit MyClass(int)` and global `MyClass m(1);`. Study note: this is old-style coverage via grep rather than structured IR checks.

## `sources/llvm-project/clang/test/DebugInfo/CXX/cxx0x.cpp`
Purpose: no-crash coverage for C++11 `auto` and `decltype` in templates under limited debug info. Key symbols are `PR9414::f`, `PR13570::A<T>::f`, and explicit instantiation `A<int>`. Integration is DI resilience to modern type deduction constructs.

## `sources/llvm-project/clang/test/DebugInfo/CXX/cxx1y.cpp`
Purpose: checks debug info for `auto` return functions, imported entities from `using`, and static member functions defined out of class. Key symbols are `foo::func`, `ns::f2/f3`, and the compile unit’s `imports:` list. Study note: the FIXME notes a scope mismatch for the static member definition.

## `sources/llvm-project/clang/test/DebugInfo/CXX/debug-info-constexpr-array.cpp`
Purpose: verifies `extraData` emission on debug members for constexpr static arrays of supported integer-like element types, and its absence for unsupported 128-bit/floating arrays. Key symbols are `Test::STR/NUMS/SHORTS/INTS/LONGS/NEG/I128/U128/FLOATS/DOUBLES`. Integration is richer constant-value attachment to DI member declarations.

## `sources/llvm-project/clang/test/DebugInfo/CXX/debug-info.cpp`
Purpose: wide regression set for incomplete arrays, namespaces, pointer-to-members, friend templates, local vars, virtual bases, forward declarations, and function parameter debug info across Linux/MSVC. Key symbols include `Identity`, `A<int>`, `pr14763::foo`, `pr9608::incomplete`, `pr16214::a/b`, and many `CHECK` anchors. Study note: this is another “kitchen sink” DI file with multiple historically buggy interactions.

## `sources/llvm-project/clang/test/DebugInfo/CXX/decl-member-call.cpp`
Purpose: ensures declared-but-undefined member and nonmember functions still get attached `DISubprogram` metadata when called. Key symbols are `nonmember`, `S::member`, and `main`. Integration role: declaration metadata emission for call sites, important for later call-site info and debugger correlation.

## `sources/llvm-project/clang/test/DebugInfo/CXX/decl-nested.cpp`
Purpose: verifies nested-class context does not break declaration/definition pairing for enclosing constructors, methods, and destructors. Key symbols are `OuterClass`, `InnerClass`, `OuterClass1::Bar`, `OuterClass2::~OuterClass2`, and their `DECL` subprograms. Study note: the inner static member forces type generation before the out-of-line definition.

## `sources/llvm-project/clang/test/DebugInfo/CXX/defaulted-template-alias.cpp`
Purpose: checks `-gtemplate-alias` emits a `DW_TAG_template_alias` even when alias parameters have defaults, though only the explicitly bound arg is currently described. Key symbols are alias `A`, base types `X`/`Y`, and global `A<int> a`. Risk: the FIXME documents missing defaulted-arg metadata rather than treating it as a failure.

## `sources/llvm-project/clang/test/DebugInfo/CXX/deleted.cpp`
Purpose: verifies deleted constructors, assignment operators, ref-qualified methods, and static methods are emitted with `DISPFlagDeleted`. Key symbol is class `deleted` and local `obj1` forcing some emission. Integration is C++11 deleted-function representation in debug metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/dependent-template-alias.cpp`
Purpose: checks debug emission for a dependent template alias resolved inside a class typedef and then used as a member type. Key symbols are alias `A`, `S<I>::AA`, member `aa`, and global `S<0> s`. Study note: this ensures alias identity survives dependency resolution.

## `sources/llvm-project/clang/test/DebugInfo/CXX/dependent-template-type-scope.cpp`
Purpose: verifies typedef members of a template instantiation are scoped to the instantiated composite type. Key symbols are `Y<T>::outside`, member `o`, and global `Y<> y`. Integration is correct scope assignment after default template-arg substitution.

## `sources/llvm-project/clang/test/DebugInfo/CXX/destroy-helper.cpp`
Purpose: checks debug info for MSVC global-array destructor helper on an array of an unnamed aggregate. Key symbols are `b`, `a`, global array `e[]`, and artificial `__cxx_global_array_dtor`. Study note: line-0 artificial helper location is central.

## `sources/llvm-project/clang/test/DebugInfo/CXX/destructor.cpp`
Purpose: regression that destructor cleanup for a local object after a conditional block has a line-table entry on the source line where the scope ends. Key symbols are `B`, `fn(B)`, global `i`, and `foo`. Integration is cleanup-placement line attribution.

## `sources/llvm-project/clang/test/DebugInfo/CXX/determinism.cpp`
Purpose: ensures debug-info emission is deterministic across repeated compiles of a template-heavy TU. Key symbols are recursive template `C<N>::f<M>()` and `int x = C<0>().f<64>();`. Integration is metadata ordering stability.

## `sources/llvm-project/clang/test/DebugInfo/CXX/difile_entry.cpp`
Purpose: regression that `DIFile` uses canonical filename/directory splitting when the path is under the compilation directory. Key symbols are `static int i = x();`, `__cxx_global_var_init`, and `_GLOBAL__sub_I_difile_entry.cpp`. Study note: it is about stable file identity in debug metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/dllimport-base-class.cpp`
Purpose: ensures full debug definitions are emitted for classes imported from DLLs when needed as bases or method owners. Key symbols are `ImportedAfterCompletion`, `OutOfLineCtor`, `ImportedBase`, `DerivedFromImported`, `ImportedMethod`. Integration role: Windows import semantics should not force unusable forward-only DI for debugger member inspection.

## `sources/llvm-project/clang/test/DebugInfo/CXX/dtor-implicit-args.cpp`
Purpose: checks artificial implicit destructor args in debug info for Itanium (`vtt`) and MSVC (`should_call_delete`) ABIs. Key symbols are `B`, `A : virtual B`, global `a`, and the destructor subroutine-type checks. Study note: this is explicitly ABI-sensitive debug signature modeling.

## `sources/llvm-project/clang/test/DebugInfo/CXX/dup-fwd-decl.cpp`
Purpose: regression that a nested type used through a pointer member does not get multiple forward declarations in standalone debug info. Key symbols are `Test`, nested `data`, pointer `reserved`, and global `t`. Integration is deduplication of nested-type DI nodes.

## `sources/llvm-project/clang/test/DebugInfo/CXX/enum-class.cpp`
Purpose: verifies enum-class flags, underlying types, forward declarations, namespace-scoped enum completion, and no-crash template use of enum classes. Key symbols are enums `A/B/C/D/Z`, namespaces `test2`–`test6`, and `PR14029::Test`. Study note: good reference for forward-declared enum DI and `DIFlagEnumClass`.

## `sources/llvm-project/clang/test/DebugInfo/CXX/enum-i128.cpp`
Purpose: checks debug info for enum class values backed by 128-bit integer types, including signedness. Key symbols are `enum class uns : __uint128_t` and `sig : __int128`. Integration is wide-integer constant serialization into `DIEnumerator`.

## `sources/llvm-project/clang/test/DebugInfo/CXX/enum-metadata-collision.cpp`
Purpose: crash regression for temporary metadata collisions when template records and their enum users are instantiated in separate local scopes. Key symbols are `Struct1<T>::enumValue1`, local `Struct3`, and functions `function2/3`. Integration is DI node uniquing/resolution.

## `sources/llvm-project/clang/test/DebugInfo/CXX/enum.cpp`
Purpose: verifies compile-unit enum lists, enum scoping/identifiers, negative enumerators, used-enum globals on MSVC, and suppression of dependent-enum debug info. Key symbols are namespaces `test1`–`test4`, plus dependent `test4::S<T>`. Study note: this spans both DWARF CU enum lists and Windows global-constant modeling.

## `sources/llvm-project/clang/test/DebugInfo/CXX/explicit-cast.cpp`
Purpose: ensures reinterpret-cast uses of object, member, and pointer-to-member types force sane debug info for all involved record/typedef types. Key symbols are `Foo`, `Bar`, `Baz`, `Qux`, `Quux`, typedefs `TD/TD1`, and global `Val`. Integration is type reachability into DI through explicit casts.

## `sources/llvm-project/clang/test/DebugInfo/CXX/explicit-this.cpp`
Purpose: checks debug signatures for C++23 explicit object parameters (`this Foo&& self`). Key symbol is `Foo::Bar(this Foo&& self)` and its subroutine type using an rvalue-reference to `Foo`. Integration is new language-feature support in method DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/export_symbols.cpp`
Purpose: verifies `DIFlagExportSymbols` on anonymous inner classes whose members are exported into an enclosing class scope. Key symbol is `struct A { struct { int y; }; } a;`. Study note: this is niche but important for debugger symbol visibility on anonymous aggregates.

## `sources/llvm-project/clang/test/DebugInfo/CXX/fdebug-info-for-profiling.cpp`
Purpose: checks `-fdebug-info-for-profiling` adds linkage names in low DI modes and enables discriminator/sample-probe passes in appropriate optimization/profile configurations. Key symbol is `foo()`, plus pass-manager RUN lines. Integration role: profiling-friendly debug enrichment and pipeline changes.

## `sources/llvm-project/clang/test/DebugInfo/CXX/field-access.cpp`
Purpose: verifies member access-level flags in debug info for public vs private data members. Key symbol is class `A` with members `p` and `pr`, plus global `a`. Simple but ABI-relevant for debugger visibility semantics.

## `sources/llvm-project/clang/test/DebugInfo/CXX/fn-template.cpp`
Purpose: ensures function-template instantiation debug info carries template parameter metadata and instantiated record names. Key symbols are `XF<T>`, `fx(XF<T>)`, and explicit instantiation `template int fx(XF<int>);`. Integration is template-type parameter emission in DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/friend.cpp`
Purpose: regression that friend declarations do not emit `DW_TAG_friend`, avoiding unnecessary debug bloat. Key symbols are `MyFriend`, `SomeClass`, `SomeClass::SomeType`, and `MyFriend::func`. Study note: the absence check is the main point.

## `sources/llvm-project/clang/test/DebugInfo/CXX/function-context.cpp`
Purpose: checks that member, namespace, global, and artificial global-init functions use the right debug scope (`C`, `ns`, or file). Key symbols are `C::member_function`, `C::static_member_function`, namespace `ns`, `global_function`, and `global_initialized_variable`. Integration is function-context correctness in DWARF v5 with `DIFile` checksums.

## `sources/llvm-project/clang/test/DebugInfo/CXX/fwd-ref.cpp`
Purpose: ensures fully used record types `bar` and `baz` are emitted as complete definitions rather than forward declarations. Key symbols are constructors `baz(int)`, `bar(int)`, and `main`. Integration is basic type-completion under limited DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/fwd-template-param.cpp`
Purpose: checks optional emission of template parameter children on forward-declared template instantiations under `-debug-forward-template-params`. Key symbol is `A<int> *p;`. Study note: this is purely about whether forward-decl DI carries template-arg detail.

## `sources/llvm-project/clang/test/DebugInfo/CXX/gline-tables-only-codeview.cpp`
Purpose: verifies that even in `line-tables-only` CodeView mode, some scoped function/type records are still emitted when needed for function-scope entities such as methods and lambdas. Key symbols are `NS::C`, `lambda1`, `lambda2`, `lambda_params`, and `test`. Integration role: low-info Windows debug usability.

## `sources/llvm-project/clang/test/DebugInfo/CXX/gline-tables-only.cpp`
Purpose: opposite-side regression that `line-tables-only`/`line-directives-only` modes do not emit type/variable/friend/inheritance debug records. Key symbols are namespace `NS`, classes `C/D/E/F`, globals `c/d/e/f`. Study note: absence of rich DI is the assertion.

## `sources/llvm-project/clang/test/DebugInfo/CXX/global-ctor-dtor.cpp`
Purpose: checks debug info for compiler-generated global/static ctor-dtor helpers across Itanium, Apple kext, and MSVC. Key symbols are globals `glob`, `array`, local static `stat`, template static data member `FooTpl<T>::sdm_tpl<U>`, and many artificial helper names. Integration is ABI-specific helper naming plus artificial `DISubprogram` emission.

## `sources/llvm-project/clang/test/DebugInfo/CXX/global.cpp`
Purpose: ensures repeated references to the same namespace-scope constant produce only one global debug entry. Key symbols are `ns::cnst` and `f1()`. Integration is global-constant dedup in compile-unit metadata.

## `sources/llvm-project/clang/test/DebugInfo/CXX/globalinit-loc.cpp`
Purpose: verifies `_GLOBAL__sub_I_*` helper subprograms are artificial and not associated with a source line, even when surrounding code comes from line-directive-altered headers. Key symbols are class `A`, global `a`, and `f()`. Study note: line `0` scope is intentional.

## `sources/llvm-project/clang/test/DebugInfo/CXX/globalinit.cpp`
Purpose: checks debug locations on multiple `__cxx_global_var_init*` helpers, including suppression for `nodebug` globals. Key symbols are `crash`, `test`, statics `i/j/k`, and `main`. Integration is per-global initializer DI emission policy.

## `sources/llvm-project/clang/test/DebugInfo/CXX/hotpatch-aarch64.cpp`
Purpose: verifies `/hotpatch` is accepted on Windows AArch64 and sets the hotpatchable flag in debug symbols even without explicit `/hotpatch` because the target is always hotpatchable. Key symbol is trivial `main`; integration is driver/object debug-flag propagation.

## `sources/llvm-project/clang/test/DebugInfo/CXX/hotpatch-arm.cpp`
Purpose: same hotpatchability check for Windows ARM. Key symbol is `main`; integration is compile flag to CodeView symbol-flag propagation on ARM.

## `sources/llvm-project/clang/test/DebugInfo/CXX/hotpatch.cpp`
Purpose: verifies `/hotpatch` on x86_64 Windows both marks CodeView symbols as hotpatchable and forwards `-functionpadmin` to the linker. Key symbol is `main`; integration spans frontend, linker driver, and debug symbol flags.

## `sources/llvm-project/clang/test/DebugInfo/CXX/incomplete-types.cpp`
Purpose: checks `-gomit-unreferenced-methods` yields a class definition with empty `elements` when methods are mostly unused. Key symbols are `t1::f1/f2` and out-of-line `f1`. Integration is type skeleton emission under method omission policies.

## `sources/llvm-project/clang/test/DebugInfo/CXX/indirect-field-decl.cpp`
Purpose: regression for indirect-field debug metadata produced by anonymous unions and their member-pointer use in templates. Key symbols are `Bar`, anonymous union member `i2`, and `Foo<Bar, &Bar::i2>`. Study note: indirect-field layout and union member metadata are the interesting pieces.

## `sources/llvm-project/clang/test/DebugInfo/CXX/inheriting-constructor.cpp`
Purpose: checks debug info for synthesized inheriting constructors and the inlined base-constructor body. Key symbols are `A(int, ...)`, `B : A { using A::A; }`, and `foo()` constructing `B`. Integration is constructor synthesis plus inline-at location tracking.

## `sources/llvm-project/clang/test/DebugInfo/CXX/inline-dllexport-member.cpp`
Purpose: verifies inline `dllexport` static data members get global debug info. Key symbol is `s::ui`. Integration is Windows linkage/export semantics feeding `DIGlobalVariable`.

## `sources/llvm-project/clang/test/DebugInfo/CXX/inlined.cpp`
Purpose: regression that inlined base-constructor calls in member initializer chains still carry debug locations pointing at the right source column. Key symbols are `WithDtor`, `Base`, `Forward`, `A`, `B`, and their constructors. Integration is inline debug location attribution during ctor chaining.

## `sources/llvm-project/clang/test/DebugInfo/CXX/lambda-capture-packs.cpp`
Purpose: extensive C++26 debug-info regression for lambda capture packs, structured bindings, `this`, and mixed local captures. Key symbols are `capture_pack`, `capture_pack_and_locals`, `Foo::capture_pack_and_this`, `capture_binding_and_param_pack`, and many `args/params/es` member checks. Study note: this is the key file here for how Clang models pack-expanded captures as repeated `DW_TAG_member` entries.

## `sources/llvm-project/clang/test/DebugInfo/CXX/lambda-expressions.cpp`
Purpose: checks debug info for global lambdas, `extern "C"` lambdas, local lambdas with value/reference/array captures, and their `operator()` subprograms. Key symbols are globals `var`, `cvar`, functions `a/b/c/d`, struct `D`, and capture members `x/y`. Integration is lambda-closure type construction and capture-member DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/lambda-this.cpp`
Purpose: verifies implicit `this` capture becomes an explicit member in lambda debug info with pointer type. Key symbols are `D::d(int)` and the lambda returning `this->x`. Integration is closure-member modeling for `this`.

## `sources/llvm-project/clang/test/DebugInfo/CXX/lambda.cpp`
Purpose: line-tables-only regression for lambda capture initialization vs lambda declaration/call source locations. Key symbol is `lambda_in_func(int &ref)` with a reference-capturing local lambda. Study note: this is about precise line/column attribution, not rich type DI.

## `sources/llvm-project/clang/test/DebugInfo/CXX/large-constant.cpp`
Purpose: no-crash regression for debug info with large `__uint128_t` constants. Key symbols are typedef `word128`, `m126`, and `foo()`. Integration is wide-constant handling in DI/codegen.


