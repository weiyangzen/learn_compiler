## `sources/llvm-project/clang/test/AST/ast-dump-records-json.cpp`
- Purpose: regression test for `-ast-dump=json` on record-like declarations in C++17, covering forward declarations, complete definitions, bit-fields, anonymous structs/unions, arrays/flexible arrays, unions, and inheritance metadata.
- Important symbols/config: `A/C/D/E/G`, `Base1..Base3`, `Derived1..Derived6`; `RUN` uses `%clang_cc1 -ast-dump=json`; checks are auto-generated (`gen_ast_dump_json_test.py`) and validate JSON keys like `definitionData`, `bases`, `inner`, `previousDecl`, `isBitfield`, `IndirectFieldDecl`, `writtenAccess`, `isVirtual`, `isPackExpansion`.
- Dependencies: Clang cc1 JSON AST dumper, `FileCheck`, C++17 parsing, builtin injected records (`__NSConstantString_tag`, `__va_list_tag`).
- Integration role: pins the JSON schema and emitted semantic flags for `CXXRecordDecl` nodes, especially implicit child nodes and record property computation.
- Risks: highly brittle to formatting/schema drift and source offset changes; even harmless AST JSON field reordering, added properties, or builtin-record behavior can break the test.
- Study notes: compare `struct C`/`union G` for anonymous-member lowering; `Derived3/4/5/6` show how virtual/access/pack-expansion bases surface in JSON; `Base*` sections also show implicit special members appearing in `inner`.

## `sources/llvm-project/clang/test/AST/ast-dump-records.c`
- Purpose: text AST-dump coverage for C records/unions, including serialization via PCH and re-dump with `-ast-dump-all`.
- Important symbols/config: forward decls `A/B/E/F`; definitions `A/C/D/E/G`; `RUN` pipeline normalizes PCH noise with `sed`; checks focus on `RecordDecl`, `FieldDecl`, `ConstantExpr`, `IntegerLiteral`, `IndirectFieldDecl`.
- Dependencies: C mode cc1 AST dump, PCH emit/load, `FileCheck`, `sed`.
- Integration role: verifies the C AST printer’s handling of bit-fields, unnamed bit-fields, anonymous struct/union members, implicit anonymous container fields, and flexible array members.
- Risks: line-relative `CHECK-NEXT` chains are sensitive to any printer wording change; serialization path can diverge subtly from direct parse output.
- Study notes: unlike the C++ variants, records are plain `RecordDecl` without `DefinitionData`; the anonymous union/struct checks are the clearest place to study how `IndirectFieldDecl` is printed in C.

## `sources/llvm-project/clang/test/AST/ast-dump-records.cpp`
- Purpose: C++ text AST-dump counterpart to the C test, extended with C++ record semantics, inheritance, implicit special members, lambda/full-expression cleanup behavior, and static constexpr initialization.
- Important symbols/config: same record family `A/C/D/E/G`, bases/deriveds `Base1..Derived6`, plus `NonTrivial`, `CheckFullExpression`, `CheckNoCleanup`; `RUN` uses C++17 and PCH round-trip.
- Dependencies: C++17 AST dump, special-member synthesis, inheritance analysis, `ExprWithCleanups`, lambda/object temporary nodes.
- Integration role: locks down `CXXRecordDecl` printer output for `DefinitionData` summaries, implicit record redecls, anonymous members, base specifier rendering, and field initializers that do or do not create cleanup wrappers.
- Risks: very sensitive to any change in special-member analysis or dump wording; base-specifier formatting and cleanup emission are historically easy to perturb.
- Study notes: `A` shows the minimal “trivial POD-like” `DefinitionData`; `C/G` show `has_variant_members` plus anonymous member plumbing; `CheckFullExpression` vs `CheckNoCleanup` is a compact probe for when Clang wraps initializers in cleanup nodes.

## `sources/llvm-project/clang/test/AST/ast-dump-recovery.c`
- Purpose: regression coverage for `-frecovery-ast` in C mode, ensuring invalid constructs still produce dumpable `RecoveryExpr` nodes instead of crashing.
- Important symbols/config: malformed calls/operators/casts in `unmatch_arg_call`, `postfix_inc`, `unary_address`, `test1..test4`, `test7`, `test8`; `RUN` uses `not %clang_cc1 ... -frecovery-ast -fno-recovery-ast-type -ast-dump`.
- Dependencies: Clang recovery-AST machinery, diagnostic emission, AST dumper support for `contains-errors`.
- Integration role: exercises recovery wrapping in variable initializers, static locals, assignments, compound assignments, logical/comma/conditional operators, casts, builtin misuse, invalid enum constants, and bad array/function uses.
- Risks: intentionally invalid code means name mismatches and parse errors are part of the test surface; the visible `test8_GH50320_b` vs `test_8GH50320_b` mismatch is especially brittle and easy to misread during maintenance.
- Study notes: this file emphasizes structural survival, not recovered type quality; many checks only require the erroneous subtree to remain traversable under `RecoveryExpr`.

## `sources/llvm-project/clang/test/AST/ast-dump-recovery.cpp`
- Purpose: C++ recovery-AST stress test, including enabled/disabled recovery modes, overload resolution failures, bad member access, invalid initialization, ctor initializers, return deduction failures, and statement recovery.
- Important symbols/config: dual `RUN` lines compare `-frecovery-ast -frecovery-ast-type` against `-fno-recovery-ast` using `CHECK` and `DISABLED`; symbols include `invalid_call`, `ambig_call`, `Foo/Foo2`, `InvalidInitalizer`, `ValueCategory`, `CtorInitializer`, `brokenDeducedReturn`, `GH112560`, `test_stmt_recovery`.
- Dependencies: C++17 parsing with exceptions enabled, overload resolution, dependent/recovery typing, AST dumper support for value categories (`lvalue`, `xvalue`), constructor init nodes, and default-member-initializer recovery.
- Integration role: validates that Clang preserves enough AST shape to dump erroneous C++ constructs and that disabling recovery suppresses these `RecoveryExpr` nodes.
- Risks: very broad and brittle; minor semantic changes can alter recovered types/categories. There is also a visible `CHECK-NEDT` typo in the `a3` initializer block that looks like a maintenance hazard.
- Study notes: `Foo2` is useful for contrasting recovery from bad member calls with partially known return types; `brokenDeducedReturn` documents an intentional limitation where later valid returns are still wrapped after deduction already failed.

## `sources/llvm-project/clang/test/AST/ast-dump-riscv-attributes.cpp`
- Purpose: narrow AST dump test for RISC-V interrupt attributes, specifically GNU-style attributes in pre-C23 syntax and C23 attribute syntax.
- Important symbols/config: `pre_c23`, `in_c23`; `RUN` uses `-triple riscv64 -std=c23 -x c -ast-dump-filter c23`; checks assert `RISCVInterruptAttr supervisor` and absence of a spurious `machine` attribute.
- Dependencies: RISC-V target support, GNU/C23 attribute parsing, AST attr dumping, `FileCheck`.
- Integration role: confirms both attribute syntaxes lower to the same AST attribute and that filtering isolates the relevant functions.
- Risks: small test but target-attribute naming or pretty-print changes will break it immediately.
- Study notes: the file is effectively a parser/AST-attr equivalence check rather than a semantic codegen test.

## `sources/llvm-project/clang/test/AST/ast-dump-sme-attributes.cpp`
- Purpose: AST dump coverage for AArch64 SME-related function type qualifiers and attributes in C++20, including methods, lambdas, typedef’d function pointers, and PCH serialization.
- Important symbols/config: `Foo` methods `f_streaming`, `f_streaming_compatible`, `f_locally_streaming`, `f_shared_za`, `f_new_za`, `f_preserves_za`, `test_lambda`, `s_ptrty`, `test_streaming_ptrty`; `RUN` enables `-target-feature +sme`.
- Dependencies: AArch64 SME front-end support, attribute parsing (`__arm_streaming`, `__arm_inout("za")`, `__arm_new("za")`, etc.), lambda lowering, function-type printing, PCH round-trip.
- Integration role: verifies SME qualifiers appear both in method signatures and as attached AST attrs, and that these qualifiers propagate into lambda call operators/conversion operators and pointer typedefs.
- Risks: highly coupled to function-type pretty-printing; SME attribute spelling or calling-convention text changes can invalidate many checks.
- Study notes: the lambda block is the richest part: it shows how SME qualifiers affect synthesized `operator()`, conversion operator, and `__invoke`.

## `sources/llvm-project/clang/test/AST/ast-dump-special-member-functions.cpp`
- Purpose: focused regression suite for `CXXRecordDecl` special-member-function property flags as printed in AST dumps.
- Important symbols/config: many tiny structs each isolate one property of default ctor, copy/move ctor, copy/move assignment, and destructor; checks target flags like `trivial`, `non_trivial`, `user_provided`, `user_declared`, `needs_implicit`, `defaulted_is_constexpr`, `has_const_param`, `needs_overload_resolution`, `exists`, `irrelevant`.
- Dependencies: C++17 special-member analysis, AST dump flag formatting, inheritance and deleted-member rules.
- Integration role: acts as a matrix test for Clang’s record semantic analysis as surfaced through the AST dumper, not through diagnostics or codegen.
- Risks: broad semantic surface with many near-duplicate cases; comments already show known gaps (`FIXME: exists`, `FIXME: defaulted_is_deleted`), so expected behavior is incomplete and may evolve.
- Study notes: good reference for mapping language rules to `DefinitionData`/special-member flags; the `DeletedDestructor`-based cases are the main probes for overload-resolution-dependent status.

## `sources/llvm-project/clang/test/AST/ast-dump-static-operators.cpp`
- Purpose: C++23 AST dump test for static call/subscript operators and how operator-call expressions are formed when the operator is static.
- Important symbols/config: `Functor::operator()`, `Functor::operator[]`, `get_functor`, `call_static_operators`; `RUN` uses `-std=c++23`; checks expect `CXXOperatorCallExpr` whose callee is a decayed function pointer to the static operator, with the object expression still passed as the first argument.
- Dependencies: C++23 static operator support, AST dumper formatting for operator calls, function-to-pointer decay, lvalue call expressions.
- Integration role: locks in AST shape for direct object calls and calls through function-returning object expressions when the selected operator member is static.
- Risks: this is new-language-surface behavior, so AST representation may still be refined; the surprising presence of the object operand despite a static operator is exactly the kind of detail likely to regress.
- Study notes: `z1/z2` vs `z3/z4` isolate the difference between variable and call-expression object operands while keeping the operator target identical.
