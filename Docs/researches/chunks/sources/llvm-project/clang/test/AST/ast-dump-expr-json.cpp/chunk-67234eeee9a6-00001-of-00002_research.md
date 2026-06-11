## `sources/llvm-project/clang/test/AST/ast-dump-expr-json.cpp`

Purpose: Clang frontend regression test for JSON AST dumping of C++ expression forms. The `RUN` line drives `%clang_cc1` with `-fcxx-exceptions`, `-std=gnu++17`, `-ast-dump=json`, and `-ast-dump-filter Test`, then checks the emitted JSON with `FileCheck`. This chunk is the first half of the file and mainly covers expression-node shape/metadata rather than semantic runtime behavior.

Important symbols/configuration:
- Minimal library scaffolding is declared inline so the test is self-contained: `std::size_t`, `std::type_info`, `std::bad_typeid`, and placement `operator new(std::size_t, void *)`.
- Test fixtures:
  - `struct S` with virtual destructor, `func(int)`, templated `foo<Ty>()`, and data member `i`.
  - `struct T : S` to exercise base/derived casts.
  - `template <typename> struct U {}` for dependent destructor/member syntax.
- Expression coverage functions:
  - `TestThrow()` checks `CXXThrowExpr` with and without operand.
  - `TestPointerToMember(...)` checks `.*`, `->*`, and calls through pointer-to-member functions.
  - `TestCasting(...)` checks `CXXConstCastExpr`, `CXXStaticCastExpr`, `CXXDynamicCastExpr`, `CXXReinterpretCastExpr`, including `castKind` and inheritance `path`.
  - `TestUnaryExpressions<Ts...>(int *p)` checks `sizeof...(Ts)`, `noexcept`, scalar/array/placement `new`, and scalar/array `delete`.
  - `TestPostfixExpressions(...)` checks direct/arrow member calls, template member calls, explicit destructor syntax, dependent destructor lookup, and `typeid(expr/type)`.
  - `TestPrimaryExpressions<Ts...>(Ts... a)` checks `this`, lambda captures (`this`, `*this`, pack captures, defaults, init-captures), lambda specifiers (`constexpr`, `mutable`, `noexcept`, trailing return), and fold expressions. The visible `CHECK` content heavily inspects lambda closure layout and generated methods like `operator()`, conversion operators, and `__invoke`.
  - ADL/non-ADL setup via `namespace NS`, `f`, `y`, and `TestADLCall` / `TestNonADLCall*` is present in source, but their `CHECK` coverage is not yet visible in this chunk.

Dependencies and integration role:
- Depends on LLVM’s test harness substitutions (`%clang_cc1`, `FileCheck`) and Clang JSON AST dumper stability.
- Lives under `clang/test/AST`, so its role is golden-output regression protection for AST schema/content. It validates not just node kinds but location/range fields, type strings, value categories, operator names, capture lowering, implicit fields, and referenced declarations.

Risks:
- Very brittle by design: checks hardcode source offsets, line/column data, mangled names, implicit nodes, and exact JSON structure. Legitimate frontend or dumper refactors can require large test updates.
- Inline fake standard-library declarations mean changes in Clang’s builtin operator resolution or ABI-facing defaults can shift expected `operator new/delete` bindings.
- Lambda checks are especially sensitive because they assert closure fields and synthesized members, which often change when Clang alters lowering details.

Study notes:
- Read this as a catalog of “what JSON AST guarantees today” for each expression family.
- The hand-written C++ above each block is usually less important than the `CHECK` assertions below it; those assertions reveal the exact AST contract being tested.
- For AST-dumper work, pay attention to recurring JSON fields here: `kind`, `type.qualType`, `valueCategory`, `castKind`, `opcode`, `operatorNewDecl`, `operatorDeleteDecl`, `typeArg`, `adjustedTypeArg`, `referencedDecl`, and lambda-generated `FieldDecl` / conversion members.
- This chunk ends mid-`TestPrimaryExpressions` verification, so conclusions should be limited to the visible expression families and partial lambda coverage.
