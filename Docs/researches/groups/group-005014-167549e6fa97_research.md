## `sources/llvm-project/clang/test/AST/arithmetic-fence-builtin.c`
Purpose: regression test for AST shape around `__arithmetic_fence` in plain parsing and PCH deserialization on `i386` and `aarch64`. Key symbols are global `v`, `addit(float,float)`, macro-controlled `FAST`, and `CHECK1`/`CHECK2`, which distinguish whether the builtin reference keeps its callable type or appears as `'void ()'` under `-fprotect-parens`; integration point is frontend expression building under `-mreassociate`; risk is high brittleness to builtin typing, cast insertion, or AST printer formatting changes.

## `sources/llvm-project/clang/test/AST/arm-mfp8.cpp`
Purpose: verifies that builtin type `__mfp8` is accepted and printed correctly across namespace, function, class, and template-specialization contexts for AArch64/Arm with `-target-feature -fp8`. Important symbols are `func1n`, class `C1`, template `S1`, and fields/params using cv-qualified `__mfp8`; dependencies are the registered Arm/AArch64 targets and AST dump output; risk is target-feature sensitivity and potential churn if `__mfp8` semantics or pretty-printing change.

## `sources/llvm-project/clang/test/AST/ast-crash-doc-function-template.cpp`
Purpose: crash-regression test for documentation handling when a documented member function triggers implicit instantiation of a documented function template. The split-file setup creates `t.h`/`t.cpp`; `MyClass::Bar` calls `Foo<int>()`, and the only assertion is that `-Wdocumentation -ast-dump-all` reaches `TranslationUnitDecl` without crashing. Integration is doc comment attachment plus template instantiation; study note: this is intentionally minimal and protects stability more than exact AST content.

## `sources/llvm-project/clang/test/AST/ast-crash-doc.cpp`
Purpose: regression for a documentation-processing crash in module/PCH-like loading when a header with docs disappears after module build. Config uses `-emit-module`, a `module.modulemap`, then deletes `Inputs/b.h` before running `-Wdocumentation -ast-dump-all`; `foo()` is declared only in the removed header and referenced from `test.cpp`. Integration is modules plus comment loading/error recovery; risk is environment sensitivity around module cache behavior, but the test only requires surviving to `TranslationUnitDecl`.

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-addrlabeldiff.c`
Purpose: checks APValue dumping for GNU label-address subtraction in C23 and across PCH serialization. The key constant is `constexpr __INTPTR_TYPE__ ar = &&l2 - &&l1;`, and the expected printed value is `AddrLabelDiff`; dependency is support for label addresses and constant evaluation in the C frontend. Risk: exotic constant kind, target/ABI dependence, and serializer coverage for nonstandard APValue forms.

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-anon-union.cpp`
Purpose: validates AST dump serialization of constexpr values involving anonymous unions nested in structs and unions. Important symbols are `S0`, `U0`, `U1`, and `Test()` locals `s0`, `u0a`, `u0b`, `u1a`, `u1b`, covering default member initializers and list-init paths. Integration is APValue pretty-printing for anonymous union field selection; risk is anonymous-field naming stability in dumped paths.

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-arithmetic.cpp`
Purpose: exercises APValue dumping for scalar, `__int128`, float/double, complex numbers, and arrays of complex values. `Test()` defines representative constexpr locals (`Int`, `Int128`, `ComplexInt`, `ArrayOfComplexFloat`) and checks exact normalized value rendering and filler semantics. Integration is constexpr evaluation plus AST printer formatting; risk is numeric formatting drift, especially for complex promotions and large integer spelling.

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-array.cpp`
Purpose: covers APValue array dumping for vectors, multidimensional arrays, structs, unions, and aggregates with default member initializers. Key types are `S0`, `U0`, `S1`; `Test()` checks element lists, zero-fillers, designated union init, and recursive aggregate layout in dumped values. Integration is constant-evaluator aggregate construction; risk is that minor changes in filler compaction or anonymous aggregate formatting break checks.

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-lvalue.cpp`
Purpose: verifies APValue dumping for constexpr lvalues and member pointers. Important symbols are globals `i`, `s`, `f`, structs `P/Q/MP`, and locals like `pi`, `pf`, `pti`, `pmi`, `pmn`, which test offsets, field paths, `nullptr`, `typeid`, and base-to-derived member-pointer adjustment. Integration role is frontend constant-evaluation metadata for lvalue bases/paths; risk is platform-layout sensitivity for offsets and path encoding.

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-struct.cpp`
Purpose: exercises constexpr struct APValue printing for nested unions, nested structs, inheritance, empty subobjects, and arrays with filler elements. Types `S0`..`S5` progressively add anonymous unions and bases, and `Test()` checks how the dump prints `base`, `field`, and `fields` entries. Integration is aggregate constant serialization across inheritance trees; study note: this file is useful for learning the printer’s compact vs expanded struct formats.

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-union.cpp`
Purpose: validates constexpr union APValue printing for direct active members and nested inner unions with default initializers. `U0`..`U3` cover scalar members, inner named unions, array members, and designated initialization of outer vs inner active fields; `Test()` checks active-member selection. Risk is high sensitivity to how active union member names are qualified in the dump.

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-vector.cpp`
Purpose: checks APValue dumping for fixed-size vector constants, including zero-filling for partially initialized vectors. `Test()` defines `v1i`, `v4i`, `v5i`, `v8i`, `v9i` using `vector_size` attributes and verifies how element groups are printed. Integration is vector constant evaluation/printing; risk is target-independent but format-sensitive because long vectors use grouped `elements` and trailing `element`.

## `sources/llvm-project/clang/test/AST/ast-dump-aarch64-mte.c`
Purpose: ensures ACLE Memory Tagging Extension wrappers lower to the expected AArch64 builtins in the AST. Dependencies are `-target-feature +mte`, `<stddef.h>`, and `<arm_acle.h>`; `test()` covers `__arm_mte_create_random_tag`, `increment_tag`, `exclude_tag`, `get_tag`, `set_tag`, and `ptrdiff`. Integration role is builtin header mapping and type conversion correctness; risk is tight coupling to builtin names/signatures like `__builtin_arm_irg` and `__builtin_arm_subp`.

## `sources/llvm-project/clang/test/AST/ast-dump-aarch64-neon-types.c`
Purpose: verifies that AArch64 exposes NEON/AAPCS64 builtin vector typedefs even without `arm_neon.h`, while non-AArch64 targets reject them. The file enumerates many scalar/vector/poly/bfloat/mfloat types, including `__mfp8`, and uses `expected-error` annotations for `x86_64` and `arm-linux-gnu`. Integration is target-predeclared type injection; risk is broad surface area, so a single target-policy change can cascade through many checks.

## `sources/llvm-project/clang/test/AST/ast-dump-aarch64-sve-types.c`
Purpose: checks implicit typedef injection for AArch64 SVE builtin types and PCH round-tripping. Important symbols are the implicit typedef names `__SVInt8_t` through `__SVCount_t`, all matched via `-ast-dump-filter __SV`. Integration is target-specific builtin type registration; risk is mostly naming/ordering churn if SVE builtin declarations change.

## `sources/llvm-project/clang/test/AST/ast-dump-amdgpu-types.c`
Purpose: validates AMDGPU-specific implicit builtin typedefs for buffer resources and named workgroup barriers. Config requires the AMDGPU registered target and checks both normal AST dumping and PCH deserialization for `__amdgpu_buffer_rsrc_t` and `__amdgpu_named_workgroup_barrier_t`. Integration is target builtin type registration; study note: this is a pure declaration-presence test, not semantic use coverage.

## `sources/llvm-project/clang/test/AST/ast-dump-anonymous-class.cpp`
Purpose: regression test for AST shape when accessing members of an anonymous subobject in regular functions, templates, and explicit instantiations. Key symbols are `S`, `accessInRegularFunction`, templated `accessInFunctionTemplate`, and its explicit instantiation; the critical invariant is placement of `MaterializeTemporaryExpr` so `MemberExpr` does not have a prvalue base. Risk is AST-node placement churn around temporaries and xvalue/lvalue modeling.

## `sources/llvm-project/clang/test/AST/ast-dump-arm-attr.c`
Purpose: checks AST printing for target-specific ARM attributes in C and across PCH. `Test` is declared with `__attribute__((interrupt))`, and `CmseTest` tests `cmse_nonsecure_call` only under `thumbv8m.base-none-eabi -mcmse`. Integration is attribute parsing/serialization with target gating; risk is target-option sensitivity.

## `sources/llvm-project/clang/test/AST/ast-dump-array.cpp`
Purpose: covers array-specific AST nodes beyond APValue dumping: lambda capture array initialization, dependent-sized arrays, and dependent array subscripting rules. Important symbols are `testArrayInitExpr`, class template `array`, and `testDependentSubscript`; checks target `ArrayInitLoopExpr`, `ArrayInitIndexExpr`, `DependentSizedArrayType`, and type computation for many `ArraySubscriptExpr` cases. Integration is semantic analysis of dependent arrays; study note: this file is useful for understanding when Clang intentionally preserves `<dependent type>` even with known element types.

## `sources/llvm-project/clang/test/AST/ast-dump-atomic-json.c`
Purpose: validates JSON AST output for `AtomicExpr`, specifically `__atomic_load_n`. `foo(int *ptr)` provides a minimal case, and checks intentionally avoid exact platform-dependent structure beyond node kind, result type, builtin name, operand cast, and memory-order literal `5` (`__ATOMIC_SEQ_CST`). Integration is JSON dumper coverage for atomic builtins; risk is portability, which the test mitigates with loose matching.

## `sources/llvm-project/clang/test/AST/ast-dump-attr-json.cpp`
Purpose: comprehensive JSON-dump coverage for declaration attributes on variables. The file exercises `alias`, `cleanup`, `deprecated`, `unavailable`, `section`, `visibility`, `tls_model`, and `availability`, including pragma-applied attributes; integration is JSON serialization of attribute payloads and source ranges. Risk is very high brittleness because checks pin offsets, ranges, field names, and attribute-specific JSON keys.

## `sources/llvm-project/clang/test/AST/ast-dump-attr-type.cpp`
Purpose: checks how attributed types survive inside `decltype` and type aliases. `x` uses `_Nonnull`, `y` uses `[[clang::address_space(3)]]`, and aliases `Ty`/`Ty1` verify that `DecltypeType` preserves the sugar/underlying `AttributedType` structure. Integration is type sugar retention in AST dumps; risk is that pretty-print or sugar-folding changes will invalidate the exact node nesting.

## `sources/llvm-project/clang/test/AST/ast-dump-attr.cpp`
Purpose: broad textual AST coverage for many declaration, statement, type, and namespace attributes in C++11, including inheritance/merging behavior. Important symbols include `TestAttributedStmt`, lambda examples in `func`, GSL suppression/owner/pointer cases, thread-safety attrs, `external_source_symbol`, and `mergeAttrTest` for attribute order preservation. Integration role is attribute parsing, attachment, inheritance, and AST printing across many subsystems; risk is breadth and order sensitivity, especially when attribute canonicalization changes.

## `sources/llvm-project/clang/test/AST/ast-dump-binding-pack.cpp`
Purpose: tests C++26 decomposition binding packs, including non-empty and empty packs, plus PCH behavior. Templates `foo`, `bar`, and `baz` exercise `BindingDecl` for head/rest/tail decomposition and pack expansion into `arr_2`; explicit instantiation via `void(*f)() = baz<int_pair>;` forces a concrete case. Integration is new structured-binding-pack AST support; risk is ongoing language-evolution churn in node kinds and pack representation.

## `sources/llvm-project/clang/test/AST/ast-dump-bpf-attr.c`
Purpose: tiny regression test ensuring BPF `btf_type_tag` survives in the printed type. The only symbol is `g`, declared as `int __attribute__((btf_type_tag("rcu"))) *`; integration is type attribute printing on the BPF target. Risk is low but tightly tied to exact pretty-print spelling.

## `sources/llvm-project/clang/test/AST/ast-dump-c-attr.c`
Purpose: verifies C23/C-style attribute syntax on vars, enums, structs, fields, parameters, and functions in C mode. Symbols `Test1` through `Test11` cover `[[deprecated]]` with and without messages; integration is C frontend attribute attachment and dump formatting rather than C++-specific paths. Risk is modest and mainly around source-range spelling for standard-attribute syntax.

## `sources/llvm-project/clang/test/AST/ast-dump-color.cpp`
Purpose: checks that `-ast-dump -fcolor-diagnostics` emits ANSI-colored textual AST while preserving structural content, comments, and attrs. The file combines doc comments, attributed statements, capability/guarded-by attributes, and an intentionally invalid constructor declaration to exercise colored diagnostics and AST output together. Integration is the colored AST printer; risk is terminal-escape and formatting brittleness, so any color theme/tokenization change can break it.

## `sources/llvm-project/clang/test/AST/ast-dump-comment-json.cpp`
Purpose: exhaustive JSON-dump coverage for parsed documentation comments. It exercises plain text, empty comments, block commands, param/tparam commands, inline commands, HTML tags, verbatim blocks, and variadic parameter docs, with generated checks that pin nested comment-node JSON. Integration is the comment parser plus JSON dumper; risk is extreme brittleness from fixed source offsets and detailed tree structure.

## `sources/llvm-project/clang/test/AST/ast-dump-comment.cpp`
Purpose: textual AST counterpart to the JSON comment test, covering the same doc-comment feature set plus more HTML tags and special commands. Important symbols are declarations like `Test_BlockCommandComment_WithArgs`, `Test_HTMLTagMultilineBCPL`, `Test_VerbatimBlockComment`, and `Test_AdditionalHTMLTags`; integration is comment parsing attached to declarations and dump rendering. Study note: this file is a good map of comment AST node kinds without JSON noise.

## `sources/llvm-project/clang/test/AST/ast-dump-concepts.cpp`
Purpose: verifies AST dumping for C++20 concepts in constrained template parameters, requires-clauses, requires-expressions, constrained `auto`, variadic concepts, and using-shadowed concepts. Key symbols are concepts `unary_concept`, `binary_concept`, `variadic_concept`, struct `Foo`, and namespace cases `GH82628`, `constraint_auto_params`, `constraint_auto_return`. Integration is concept specialization AST construction and pretty-printing; risk is complexity around implicit concept-specialization decls, substituted template depths, and deduced constrained `auto`.

## `sources/llvm-project/clang/test/AST/ast-dump-constant-expr.cpp`
Purpose: checks `ConstantExpr` nodes produced by calling `consteval` functions inside a method body, including serialization notes for unsupported APValue kinds. `Test::test()` casts several calls to `void`, and checks exact `ConstantExpr` values for int, float, complex, and `__int128`; commented-out cases document missing array/struct/union support. Integration is constant-evaluation result embedding in expression AST; study note: the `FIXME`s mark current serializer limitations.

## `sources/llvm-project/clang/test/AST/ast-dump-coroutine.cpp`
Purpose: validates explicit vs implicit AST nodes in coroutine lowering. With `Inputs/std-coroutine.h`, `Task::promise_type`, `test()`, and `test2()` check that source-written `co_await`/`co_return` are not marked implicit while compiler-synthesized promise setup, initial suspend, and implicit `CoreturnStmt` are. Integration is coroutine semantic lowering; risk is sensitive to coroutine transformation internals and helper AST node ordering.

## `sources/llvm-project/clang/test/AST/ast-dump-ctad-alias.cpp`
Purpose: regression suite for class template argument deduction through alias templates, especially transformed requires-clauses and template-parameter depth/index rewriting. Key symbols are `Out::Inner`, `Out2::AInner`, `AFoo3`, `AFoo`, `BFoo`, and namespaces `GH90209`/`GH124715`; checks focus on synthesized deduction guides and correct substitution in constraints like `Concept<T,V>` and `invocable<U, Args...>`. Integration is alias-CTAD synthesis; risk is high because template-depth bookkeeping is easy to regress.

## `sources/llvm-project/clang/test/AST/ast-dump-cxx20-reversed-operator.cpp`
Purpose: regression test for source ranges on rewritten C++20 reversed operators. `bool x = A{} != B{};` should become a `CXXRewrittenBinaryOperator` with inner `UnaryOperator '!'` and `CXXOperatorCallExpr '=='`, but the dumped source ranges must remain in original source order. Integration is rewritten-operator AST synthesis; risk is subtle range inversion bugs rather than semantic failure.

## `sources/llvm-project/clang/test/AST/ast-dump-cxx2b-deducing-this.cpp`
Purpose: checks AST dumping for explicit object parameters (`this` deduction) in several contexts. `GH116928::S::f`, templated `GH1269720::S::f/g`, and `GH130272::B::operator A(this B)` verify call representation for member syntax and conversion calls. Integration is C++23/2b explicit-object semantics; risk is evolving AST conventions as the feature matures.

## `sources/llvm-project/clang/test/AST/ast-dump-cxx2c-delete-with-message.cpp`
Purpose: verifies AST support for C++26-style deleted functions with messages. Methods `S::a`, templated `S::b`, and free `c()` should all dump as `delete` with attached `StringLiteral` messages `"foo"`, `"bar"`, `"baz"`. Integration is parsing/storage/printing of delete messages; risk is low but tied to a new language feature.

## `sources/llvm-project/clang/test/AST/ast-dump-decl-context-json.cpp`
Purpose: validates JSON output for declaration context relationships, especially out-of-line definitions reattached to the right namespace/class. Namespace `Test`, nested `NS::Function`, and `S::Method` are checked for `parentDeclContextId`, `previousDecl`, manglings, and nested `CompoundStmt`s. Integration is JSON decl-context metadata, not merely declaration dumping; risk is brittleness to ID/ordering conventions.

## `sources/llvm-project/clang/test/AST/ast-dump-decl-json.c`
Purpose: broad JSON-dump coverage for C declarations, labels, typedefs, records, enums, anonymous aggregates, indirect fields, functions, storage classes, TLS, and initializers. It also imports `Inputs/json-dump-include.h` to verify included-source locations and alias typing. Integration is the JSON dumper’s declaration schema; risk is very high because checks pin offsets, nested ranges, and many shape details.

## `sources/llvm-project/clang/test/AST/ast-dump-decl-recovery.cpp`
Purpose: ensures AST recovery after missing semicolons in class member declarations. Namespace `MissingSemicolon` deliberately omits semicolons after `f1() = delete` and `f2()`, and the test checks that `g1`/`g2` still appear as `CXXMethodDecl`s. Integration is parser recovery plus AST completeness; study note: this protects downstream tools that rely on partial ASTs after syntax errors.

## `sources/llvm-project/clang/test/AST/ast-dump-decl-stmts.cpp`
Purpose: checks when local declarations are wrapped in `DeclStmt` and how multi-declaration statements print. `test_func()` covers local vars and function declarations; file-scope declarations are intentionally noted as not appearing inside `DeclStmt`, and `decltype_fn` adds a trailing-return-type case. Integration is statement/declaration boundary dumping; risk is small but useful for tooling that walks local declaration statements.

## `sources/llvm-project/clang/test/AST/ast-dump-decl.c`
Purpose: textual AST baseline for C declarations, parallel to the JSON version, with extra module-mode coverage via `MODULES` and `__module_private__`. It exercises labels, typedefs, enums, records, anonymous fields, indirect fields, function prototypes/definitions, TLS vars, and module-private decls, plus a top-level `TranslationUnitDecl` sanity check. Integration is core C declaration dumping and module visibility annotations; risk is moderate because it mixes normal and module-local AST expectations.
