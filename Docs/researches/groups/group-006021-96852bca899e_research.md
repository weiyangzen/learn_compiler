## `sources/llvm-project/clang/test/Parser/cxx2c-delete-with-message.cpp`
- Purpose: parser/diagnostic coverage for C++26 `= delete("message")`, including valid string-literal form, malformed operands, and compatibility/pedantic warnings in earlier modes.
- Key details: `S` and free functions exercise plain `= delete`, empty parens, non-literal expressions, and all special members; `getMsg()` proves only a string literal is accepted syntactically. `CWG2876` checks non-function declarators and standalone-declaration rules; `GH109311` checks feature-test macro gated formatting.
- Integration/risk/study notes: depends on `-verify` label sets (`expected`, `pre26`, `compat`) rather than runtime behavior. High-value study point is how parser disambiguates deleted definitions before semantic checks and preserves mode-specific extension warnings.

## `sources/llvm-project/clang/test/Parser/cxx2c-oxford-variadic-comma.cpp`
- Purpose: tests C++2c deprecation diagnostics for variadic functions declared without the comma before C-style `...`.
- Key details: covers abbreviated function templates (`auto...`), named packs, regular parameters, explicit object parameters (`this S...`), templates, lambdas, blocks, and function pointer type spellings. Warnings distinguish “deprecated without comma” from the semantic effect that the trailing `...` creates C varargs, with notes pointing to the preceding pack and suggested fix.
- Integration/risk/study notes: relies on `-fblocks` and `-verify`; this is parser-facing syntax recovery and warning quality, not semantic template behavior. Good file for studying ambiguity between pack ellipses and varargs ellipses.

## `sources/llvm-project/clang/test/Parser/cxx2c-pack-indexing.cpp`
- Purpose: parser coverage for C++2c pack indexing syntax `...[N]`, including malformed forms and broad placement in type and expression contexts.
- Key details: `S` intentionally breaks member declarations and expressions; `SS` uses pack indexing in `requires`, bases, aliases, ctor initializers, noexcept, pointers, `new`, destructor calls, lambdas, and conversion operators. GH namespaces cover recovery from broken `requires` and destructor-name forms, plus dependent member access inside `decltype`.
- Integration/risk/study notes: this file is dense because pack indexing touches both declarator parsing and dependent-name parsing. Main risk area is parser state corruption across `...[` recovery boundaries and dependent-context ambiguity.

## `sources/llvm-project/clang/test/Parser/cxx2c-template-template-param.cpp`
- Purpose: validates parsing of C++2c template template parameters that use `auto` and `concept` in parameter lists.
- Key details: top-level and pack forms cover class templates and variable templates; `concepts`, `vars`, and `errors` namespaces focus on missing identifiers, illegal references/qualifiers, and invalid inner parameter lists. The test is mostly syntactic: many declarations exist only to ensure the grammar accepts them.
- Integration/risk/study notes: important for keeping template-parameter parsing distinct from normal `template<...>` declarations and for producing correct “extraneous `template<>`” recovery.

## `sources/llvm-project/clang/test/Parser/cxx2c-variadic-friends-ext-diags.cpp`
- Purpose: checks extension/compatibility diagnostics for C++26 variadic friend declarations in both pre-C++26 and C++2c modes.
- Key details: `friend int, long, char;` and `friend Types...;` exercise both plain comma-separated friend lists and pack expansions. `-Wpre-c++26-compat` and `-Wc++26-extensions` drive the two diagnostic modes.
- Integration/risk/study notes: purely diagnostic gating; useful for confirming the parser accepts the syntax and defers standard-version judgment to warning machinery.

## `sources/llvm-project/clang/test/Parser/cxx2c-variadic-friends.cpp`
- Purpose: full parser/semantic stress test for variadic friend declarations and friend template interactions in C++2c.
- Key details: `Errors` covers illegal repetitions, pack expansions without packs, template friend rules, and misplaced `friend`; `VS` explores dependent packs, nested dependent names, shadowing, and unsupported dependent nested-name specifiers; `length_mismatch` checks instantiation-time pack-length diagnostics.
- Integration/risk/study notes: mixes parser acceptance with deep semantic validation. High-risk area is friend parsing in dependent contexts, especially pack expansions inside elaborated and nested template names.

## `sources/llvm-project/clang/test/Parser/cxx98-enum.cpp`
- Purpose: regression for parsing enum declarations versus enum bit-fields in C++98.
- Key details: `enum E : int(0);` is treated as an enumeration bit-field style case, while brace-init form `enum F : int{0};` must fail with function-style-cast expectations.
- Integration/risk/study notes: tiny but important ambiguity test around `:` and initializer syntax in old grammar.

## `sources/llvm-project/clang/test/Parser/declarators.c`
- Purpose: broad C declarator parser recovery test covering arrays, functions, K&R forms, tagged types, enums, implicit `int`, and malformed top-level/member declarations.
- Key details: exercises VLAs, parameter arrays with qualifiers, impossible return types, duplicate K&R parameters, bad enum/member syntax, missing semicolons, tag-name misuse (`xyz`, `myenum`), and multiple historical PR regressions. Many locals intentionally verify that name lookup and recovery continue after earlier parse failures.
- Integration/risk/study notes: this is a core parser stress file for C declarator grammar. Study how diagnostics preserve later symbol usability (`a`, `test14a`, enums) instead of cascading into unrelated failures.

## `sources/llvm-project/clang/test/Parser/decls.c`
- Purpose: validates where declarations are legal in C statements and how scope/lookup behave after declaration parsing.
- Key details: checks global, block, and GNU statement-expression declarations; rejects declarations directly as `if`/`for` substatements; accepts label-followed declaration as a C23 extension. Final lookups confirm which names escape scopes (`a`, `v`, `z`, `y`) and which do not (`b`, `w`, `x`, `c`).
- Integration/risk/study notes: good reference for statement-vs-declaration parser boundaries and extension diagnostics.

## `sources/llvm-project/clang/test/Parser/declspec-recovery.c`
- Purpose: ensures parser recovery when `__declspec` syntax is used without enabling Microsoft/declspec support.
- Key details: function and property declarations both emit the same “not enabled” diagnostic under an i386 triple. `struct S` confirms recovery continues to later members.
- Integration/risk/study notes: narrow feature-gating test; useful for checking disabled-extension diagnostics happen early and cleanly.

## `sources/llvm-project/clang/test/Parser/declspec-supported.c`
- Purpose: positive counterpart proving `__declspec` parses cleanly when `-fms-extensions` or `-fdeclspec` is enabled.
- Key details: covers `__declspec(naked)` on a function and `__declspec(property(...))` on a field, with `expected-no-diagnostics`.
- Integration/risk/study notes: ensures the previous recovery test is a feature gate, not a syntax bug.

## `sources/llvm-project/clang/test/Parser/decltype-gh188014.cpp`
- Purpose: regression test for malformed `decltype` containing an anonymous `union` fragment.
- Key details: a single broken declaration expects a precise cluster of parse errors and matching notes for `(` and `{`.
- Integration/risk/study notes: crash-prevention / recovery-quality test around `decltype` parsing.

## `sources/llvm-project/clang/test/Parser/decomposed-condition.cpp`
- Purpose: tests structured binding declarations as conditions in `if`, `while`, `for`, and `switch`, currently treated as a C++2c extension.
- Key details: `Get`, `Na`, `Rst`, and `IntegerLike` provide cases for contextual conversion to `bool` or integer-like switch conditions. Each namespace isolates one control statement form and checks both extension warnings and conversion errors.
- Integration/risk/study notes: parser must accept binding-declaration grammar in condition position without breaking existing declaration-vs-expression disambiguation.

## `sources/llvm-project/clang/test/Parser/defer-ts.c`
- Purpose: parser coverage for the experimental C `defer` TS syntax enabled by `-fdefer-ts`.
- Key details: macro aliasing (`#define defer _Defer`) and direct `_Defer` spelling are both tested over expressions, compound statements, control statements, nesting, attributes, empty-body warnings, and illegal labeled/declaration substatements.
- Integration/risk/study notes: this is mostly syntactic lowering/validation. Recovery around `defer` followed by declarations or labels is the main risk.

## `sources/llvm-project/clang/test/Parser/defer-ts.cpp`
- Purpose: confirms `_Defer` is not recognized in C++ even with `-fdefer-ts`.
- Key details: a single `_Defer {}` use must diagnose as undeclared identifier under C++20.
- Integration/risk/study notes: feature isolation test between C and C++ parsers.

## `sources/llvm-project/clang/test/Parser/dep_template_spec_type.cpp`
- Purpose: regression test against nondeterministic stack overflow in dependent template type parsing.
- Key details: `Bar` uses nested dependent aliases like `C::template boop<T::p + rbits>` and `C::template bap<...>`, then derives further types from them. `expected-no-diagnostics` shows the parser/semantic path should be stable.
- Integration/risk/study notes: valuable as a parser recursion/instantiation-safety case rather than a behavior test.

## `sources/llvm-project/clang/test/Parser/designator.c`
- Purpose: tests C designated initializer parsing, especially GNU missing-`=` extension handling.
- Key details: `X` uses `[4]4` to trigger the GNU extension warning and `[5] = 7` as the normal form. Nested designators into `struct foo Y[10]` verify correct parsing and rejection when the final `=` is omitted.
- Integration/risk/study notes: small but useful for array/field designator chains and extension diagnostics.

## `sources/llvm-project/clang/test/Parser/diag-crash.c`
- Purpose: regression preventing a parser diagnostic from corrupting later preprocessor diagnostics.
- Key details: malformed bit-field/top-level declarator followed by stray `#endif` should emit both the parser and preprocessor errors cleanly.
- Integration/risk/study notes: strictly recovery/crash resistance.

## `sources/llvm-project/clang/test/Parser/diagnose_if.cpp`
- Purpose: validates parsing of `__diagnose_if__` attributes on unusual constructs and recovery when the condition references an unknown identifier.
- Key details: places the attribute on a function-try-block definition and on an out-of-line constructor definition with a malformed mem-initializer colon. Both must still diagnose undeclared `baz`.
- Integration/risk/study notes: parser must carry attributes far enough to trigger semantic checking even in otherwise broken declarations.

## `sources/llvm-project/clang/test/Parser/editor-placeholder-recovery.cpp`
- Purpose: tests editor placeholder token recovery (`<#...#>`) with and without `-fallow-editor-placeholders`.
- Key details: placeholders are inserted in type names, declarations, namespaces, using-decls, statements, casts, switch cases, member definitions, and even trigraph-adjacent text. `SUPPRESS` controls whether placeholder diagnostics are expected.
- Integration/risk/study notes: important for IDE-oriented parsing; risks are placeholder tokens breaking surrounding grammar or suppressing unrelated diagnostics.

## `sources/llvm-project/clang/test/Parser/empty-translation-unit.c`
- Purpose: checks the warning for a C translation unit containing no declarations despite containing preprocessing directives/macros.
- Key details: includes an empty header and defines a macro, then expects the ISO C warning only in C source mode, not in headers or C++ mode.
- Integration/risk/study notes: diagnostic-policy test keyed by language mode and input kind.

## `sources/llvm-project/clang/test/Parser/enableif-attr.cpp`
- Purpose: ensures `enable_if` attributes do not hide K&R-style invalid parameter lists when parsing as C.
- Key details: `f1` and `f2` use typeless parameter lists plus an attribute, expecting the standard “only allowed in a function definition” error.
- Integration/risk/study notes: parser must not let trailing attributes reclassify invalid declarators.

## `sources/llvm-project/clang/test/Parser/eof.cpp`
- Purpose: EOF recovery test for an incomplete `template` inside an anonymous class.
- Key details: FileCheck matches the exact sequence of missing `<`, `}`, class `;`, and anonymous class placement diagnostics. The file intentionally ends immediately after `template`.
- Integration/risk/study notes: useful for lexer/parser EOF edge handling and deterministic diagnostic ordering.

## `sources/llvm-project/clang/test/Parser/eof2.cpp`
- Purpose: second EOF recovery test, this time ending after `a<` inside a class definition.
- Key details: checks expression/`>`/member/brace/class diagnostics and exact error count with FileCheck.
- Integration/risk/study notes: complements `eof.cpp` for template-id EOF handling.

## `sources/llvm-project/clang/test/Parser/explicit-bool-pre-cxx17.cpp`
- Purpose: regression for `explicit(bool)` syntax in pre-C++20 modes, ensuring it warns instead of asserting/crashing.
- Key details: constructors `explicit(true)` and `explicit(false)` both produce C++20-extension warnings across C++98–17.
- Integration/risk/study notes: minimal parser robustness case around contextual parsing of `explicit(`.

## `sources/llvm-project/clang/test/Parser/explicit-bool.cpp`
- Purpose: disambiguation test for `explicit(bool)` versus older grammar interpretations across C++17 and C++20.
- Key details: `disambig::A` contains forms that looked like constructors or conversion operators pre-C++20; `B` contains cases that should be treated as `explicit(bool)` extensions earlier. Diagnostics distinguish “will be parsed as explicit(bool)” from real C++20 parsing errors and compatibility warnings.
- Integration/risk/study notes: high-value grammar study for token-sequence reinterpretation between standards.

## `sources/llvm-project/clang/test/Parser/expressions.c`
- Purpose: general C expression parser coverage and recovery.
- Key details: exercises `sizeof` vs compound literals, casts, conditional/comma/assignment precedence, `__builtin_offsetof`, `sizeof` indexing, `__extension__`, unbalanced calls/statement expressions, mandatory parentheses in `sizeof`/`alignof` type operands, and undeclared identifiers in calls.
- Integration/risk/study notes: broad sanity file for expression grammar and targeted recovery after missing `)` or malformed type-operand uses.

## `sources/llvm-project/clang/test/Parser/expressions.cpp`
- Purpose: tests postfix parsing after unary/primary expressions in C++20 and quality of associated diagnostics.
- Key details: `postfix_after_unary` rejects postfix `->`, `(`, `[` after `new`, `sizeof`, `alignof`, `noexcept`, `requires`, and label addresses; `unusual_primary_exprs` confirms postfixes *do* parse after null literals and builtin expressions.
- Integration/risk/study notes: important boundary test between unary-expression and postfix-expression parsing.

## `sources/llvm-project/clang/test/Parser/ext-int.cpp`
- Purpose: malformed `_BitInt` parser recovery test.
- Key details: broken spellings `_BitInt(32}`, `_BitInt(32* )`, and `_BitInt{32}` each expect structured delimiter/type-specifier diagnostics.
- Integration/risk/study notes: covers a newer type syntax with strong delimiter matching requirements.

## `sources/llvm-project/clang/test/Parser/extension.c`
- Purpose: checks `__extension__` handling at top level and in declaration/expression positions in C89 pedantic mode.
- Key details: top-level typedef suppresses `long long` pedantic noise; within `bar`, `__extension__` prefixes both a declaration and expressions, while the bare assignment form still warns on `long long`.
- Integration/risk/study notes: good reference for where `__extension__` alters diagnostic behavior.

## `sources/llvm-project/clang/test/Parser/extern-template-attributes.cpp`
- Purpose: validates that attributes cannot appear before `extern template` explicit instantiations.
- Key details: tests C++11 attributes, GNU attributes, and `__declspec`; the first two say attributes cannot appear here, while `__declspec` fails earlier as an unexpected unqualified-id.
- Integration/risk/study notes: narrow declaration-placement rule test.

## `sources/llvm-project/clang/test/Parser/extra-semi-resulting-in-nullstmt-in-init-statement.cpp`
- Purpose: warns on empty init-statements introduced by stray semicolons in `if`, `switch`, and range-for init positions.
- Key details: covers raw `;`, empty macro expansions, macros that expand to `;`, passthrough macros, and fix-it verification via rewriting `%t`. Regular `for (;;)` is explicitly exempt.
- Integration/risk/study notes: parser must distinguish intentional loop grammar from accidental null init-statements and respect macro-origin suppression rules.

## `sources/llvm-project/clang/test/Parser/extra-semi-resulting-in-nullstmt.cpp`
- Purpose: diagnostics and fix-its for empty statement semicolons in ordinary statement contexts.
- Key details: checks raw semicolons, blocks, macros that may or may not own the semicolon, label/case fallthrough exceptions, namespace-scope semicolons, and empty attribute statements. Comments emphasize fix-it behavior around comment preservation.
- Integration/risk/study notes: useful for statement classification and macro-aware warning suppression.

## `sources/llvm-project/clang/test/Parser/extra-semi.cpp`
- Purpose: hard parse-error coverage for semicolons appearing inside parentheses/brackets/braces where they are not allowed.
- Key details: malformed function parameter list, `while`, `for`, cast, array declarator, subscript, and initializer-list entries each have a targeted “unexpected ';'” diagnostic.
- Integration/risk/study notes: straightforward delimiter recovery test.

## `sources/llvm-project/clang/test/Parser/for.cpp`
- Purpose: parser recovery for malformed `for` statements in C++.
- Key details: missing semicolons are tested in assignment, declaration, and condition-declaration forms; `for (;);` is rejected because the middle condition semicolon is missing.
- Integration/risk/study notes: concise regression around `for` clause separator handling.

## `sources/llvm-project/clang/test/Parser/fp-floatcontrol-syntax.cpp`
- Purpose: validates syntax, scope restrictions, and mode interactions for `#pragma float_control`.
- Key details: covers file/namespace/linkage/function scope legality, malformed extra arguments, push/pop stack forms, and incompatibilities between `precise` and `except` depending on floating-point mode macros (`STRICT`, `FAST`, etc.). Also checks interaction with `#pragma STDC FENV_ACCESS ON`.
- Integration/risk/study notes: mixed parser + pragma-state semantic test; important for pragma scope tracking and floating-point mode consistency diagnostics.

## `sources/llvm-project/clang/test/Parser/friend-concept.cpp`
- Purpose: ensures concept declarations cannot appear as friends or in class scope where disallowed.
- Key details: various permutations of `friend concept` and `concept friend` produce either “friend declaration cannot be a concept” or parse errors; a bare `concept fooable;` inside the class is also rejected for scope reasons.
- Integration/risk/study notes: grammar/semantic boundary test for C++20 concepts.

## `sources/llvm-project/clang/test/Parser/function-decls.c`
- Purpose: AST-print smoke test for complex function declarators.
- Key details: `foo` computes `sizeof` of nested function-pointer and parameterized function-pointer types, including a function returning a pointer to function. No diagnostics are verified; the main contract is that parsing and pretty-printing succeed.
- Integration/risk/study notes: useful for declarator-shape coverage more than diagnostics.

## `sources/llvm-project/clang/test/Parser/function-parameter-limit.cpp`
- Purpose: checks the frontend limit on function parameter count.
- Key details: macro expansion generates huge parameter lists for both a function declaration and a function-returning-function-pointer declaration; the expected error occurs once the limit is exceeded and later parameters are ignored.
- Integration/risk/study notes: parser scalability / diagnostic truncation test.

## `sources/llvm-project/clang/test/Parser/gcc-__final-compatibility.cpp`
- Purpose: GNU compatibility diagnostics for `__final` used instead of standard `final`.
- Key details: applies to a class inheritance clause and a virtual member declaration across C++98 and C++11 with `-fgnu-keywords`.
- Integration/risk/study notes: simple extension-warning test.

## `sources/llvm-project/clang/test/Parser/gcc-for-loop-init-compatibility.c`
- Purpose: compatibility warning for declarations in `for` loop initializers before C99.
- Key details: same source is run as C89, GNU89, and C99; only non-C99 modes warn that GCC disallows the construct before C99.
- Integration/risk/study notes: language-mode-sensitive parser diagnostic.

## `sources/llvm-project/clang/test/Parser/generic-selection-type-extension-pedantic.c`
- Purpose: pedantic-warning placement test for Clang’s extension allowing a type as `_Generic`’s controlling operand.
- Key details: first `_Generic(int, ...)` warns as C2y extension; second `_Generic(12, ...)` is the standard baseline.
- Integration/risk/study notes: focused on exact warning site rather than deep behavior.

## `sources/llvm-project/clang/test/Parser/generic-selection-type-extension.c`
- Purpose: broad coverage for Clang’s `_Generic(type, ...)` extension in C and C++ modes.
- Key details: accepts simple, tagged, array, pointer-to-array, `__typeof__`, and locally defined types; rejects parenthesized type names; in C++ adds dependent names like `S<int>::T<inst>::foo` and ensures ordinary initialization expressions are not misparsed as type operands. `bar` uses `_Generic` in a template default argument.
- Integration/risk/study notes: key parser disambiguation file between type-id and expression in `_Generic`’s first slot.

## `sources/llvm-project/clang/test/Parser/gh110231.cpp`
- Purpose: regression against stack overflow when parsing concepts constrained by earlier `auto` non-type template parameters.
- Key details: `template < C1 auto V, C2< V > auto>` is the entire interesting case.
- Integration/risk/study notes: small but important for concept-constraint dependent parsing.

## `sources/llvm-project/clang/test/Parser/gh114815.cpp`
- Purpose: regression for macro-expanded `decltype` used as an identifier.
- Key details: `ID(decltype)` expands into `extern int decltype;`, which should diagnose as malformed `decltype`.
- Integration/risk/study notes: confirms keyword handling survives macro substitution.

## `sources/llvm-project/clang/test/Parser/gh137861.cpp`
- Purpose: ensures attributes cannot prefix pragma directives and that parser recovery is stable.
- Key details: GNU and C++11 attributes are placed immediately before `#pragma clang attribute push` and `#pragma clang __debug dump`, all expecting “attribute list cannot appear here”.
- Integration/risk/study notes: tests pragma/declaration boundary enforcement.

## `sources/llvm-project/clang/test/Parser/gh186582.cpp`
- Purpose: malformed token-sequence regression around `::template operator`.
- Key details: broken call-like syntax `a(   ::template operator` should produce matched-paren and type-related diagnostics without crashing.
- Integration/risk/study notes: recovery stress around highly ambiguous C++ tokens.

## `sources/llvm-project/clang/test/Parser/gh30908-scope-balance-on-invalid-var-direct-init-1.cpp`
- Purpose: regression for scope balance after invalid direct initialization involving namespaces and static member definitions.
- Key details: failed use of `Hexagon::NoRegister` inside a function and again in `HexagonMCChecker::Unconditional` should not corrupt later parsing; file is run with low error limit.
- Integration/risk/study notes: scope-stack integrity under early semantic errors is the main concern.

## `sources/llvm-project/clang/test/Parser/gh30908-scope-balance-on-invalid-var-direct-init-2.cpp`
- Purpose: related scope-balance regression in the presence of a missing include and invalid static member initialization.
- Key details: despite `<non-exist-header>`, later class/template declarations and `E<Z> Z::e(&__UNKNOWN_ID__);` must parse far enough for the intended diagnostics.
- Integration/risk/study notes: guards against parser desynchronization after preprocessor failure plus bad initializer.

## `sources/llvm-project/clang/test/Parser/gh48527.cpp`
- Purpose: malformed lambda + attribute recovery test.
- Key details: deeply broken `__attribute__((b(({` inside a lambda declarator should emit matched-delimiter diagnostics, missing lambda body, and final brace recovery.
- Integration/risk/study notes: another crash-prevention case at the intersection of lambda parsing and GNU attributes.

## `sources/llvm-project/clang/test/Parser/gh64836.cpp`
- Purpose: Objective-C++ header parsing regression with keywords/decl-specifiers in unusual positions.
- Key details: stray `p`, Objective-C++ `private:` keyword rules, member function parsing, and `decltype(f)` inside a template argument collectively test recovery without losing the class body.
- Integration/risk/study notes: mixed-language mode makes keyword interpretation fragile here.

## `sources/llvm-project/clang/test/Parser/goto.c`
- Purpose: parses `goto` and local label declarations, especially duplicate or undeclared labels.
- Key details: `goto ;` diagnoses missing identifier; nested blocks with `__label__` test local-label scope, redeclaration, and undeclared-label errors.
- Integration/risk/study notes: useful for label scope handling in the parser/semantic layer.

## `sources/llvm-project/clang/test/Parser/if-scope-c90.c`
- Purpose: demonstrates C90 scope rules for enum constants declared in an `if` condition’s `sizeof(enum {...})`.
- Key details: returning `a` and `b` after the `if` is valid in C90, so `expected-no-diagnostics`.
- Integration/risk/study notes: paired with the C99 file to document standard-version scope changes.

## `sources/llvm-project/clang/test/Parser/if-scope-c99.c`
- Purpose: counterpart showing C99 narrows the scope of enum constants introduced within the `if` condition.
- Key details: returning `b` after the `if` is an undeclared-identifier error.
- Integration/risk/study notes: targeted standards-difference test.

## `sources/llvm-project/clang/test/Parser/implicit-casts.c`
- Purpose: semantic parser test for implicit conversions and promotions in C.
- Key details: covers scalar-to-complex assignments, passing complex to `int`, function-to-integer assignment error, and compound-assignment promotions from `char` to `short`/`int`.
- Integration/risk/study notes: not a deep parser file, but ensures basic expression typing still works after declaration parsing.

## `sources/llvm-project/clang/test/Parser/knr_parameter_attributes.c`
- Purpose: verifies attributes on both prototyped and K&R-style parameter declarations.
- Key details: `__unused__` appears on a modern parameter and in the old-style parameter declaration list; both should parse cleanly under C99 with warnings-as-errors.
- Integration/risk/study notes: good niche coverage for legacy declarator syntax plus attributes.

## `sources/llvm-project/clang/test/Parser/labeled-break-continue.c`
- Purpose: tests named `break`/`continue` syntax for C2y and the `-fnamed-loops` extension path.
- Key details: labels `x1`/`x2` annotate loops; “disabled” verify prefixes ensure older modes emit the right gating errors while enabled modes accept the syntax.
- Integration/risk/study notes: language-feature gate with no semantic body complexity.

## `sources/llvm-project/clang/test/Parser/lambda-misplaced-capture-default.cpp`
- Purpose: diagnostics for lambda capture defaults placed incorrectly or redundantly.
- Key details: covers bare `&`/`=` misplaced after captures, invalid init-captures, duplicate `&` under `&` default, `this` capture misuse, pack captures, and a GH regression involving braced-init construction.
- Integration/risk/study notes: strong grammar test for lambda capture lists, especially pack and init-capture combinations.

## `sources/llvm-project/clang/test/Parser/lax-conv.cpp`
- Purpose: PowerPC/AltiVec VSX parser+semantic coverage for deprecated lax vector conversions.
- Key details: defines many vector types, then tests implicit vs explicit conversions in returns, arguments, arithmetic, bool-vector compatibility, and pixel-vector compatibility. Diagnostics are target-dependent via different verify prefixes (`nonaix`, `novsx`, `aix`).
- Integration/risk/study notes: not about syntax ambiguity, but about preserving vector-type parsing and target-specific deprecation warnings.

## `sources/llvm-project/clang/test/Parser/macro-braces-recovery.cpp`
- Purpose: recovery tests when macro arguments contain braced initializer lists without protective parentheses.
- Key details: `M(0 {,})` and `EQ(F,Foo{1,2});` both trigger “too many arguments” and the note about parenthesizing braced initializer lists, alongside downstream parse/overload errors.
- Integration/risk/study notes: useful for macro-argument tokenization diagnostics and for ensuring later semantic checks still run.

## `sources/llvm-project/clang/test/Parser/macro-expansion-recovery.cpp`
- Purpose: verifies parser recovery when macro expansions inject malformed token sequences.
- Key details: macros produce missing commas in enums/structured bindings, broken template argument lists (`<int!`), and invalid member declarations (`F::{`). Each case checks that the user-facing diagnostic references the expanded construct, not just raw macro text.
- Integration/risk/study notes: classic macro-recovery quality file.

## `sources/llvm-project/clang/test/Parser/matrix-type-disabled.c`
- Purpose: confirms matrix types are disabled by default.
- Key details: `__has_extension(matrix_types)` must be false, and a `matrix_type(5, 5)` typedef emits the feature-gate diagnostic.
- Integration/risk/study notes: straightforward extension gating.

## `sources/llvm-project/clang/test/Parser/max-tokens.cpp`
- Purpose: tests `#pragma clang max_tokens_here` and `max_tokens_total` syntax plus warning emission.
- Key details: malformed/missing integer arguments and extra-token cases are covered, then macros choose scenarios where the actual source-token counts exceed explicit or command-line-set limits.
- Integration/risk/study notes: pragma parser + preprocessor accounting integration.

## `sources/llvm-project/clang/test/Parser/ms-anachronism.c`
- Purpose: Microsoft-extension parsing warning for applying `__cdecl` to a non-function type.
- Key details: anonymous `struct {} __cdecl s;` parses but warns that the convention only applies to function types.
- Integration/risk/study notes: tiny calling-convention placement test.

## `sources/llvm-project/clang/test/Parser/ms-empty-enum.c`
- Purpose: Microsoft extension diagnostics for empty enums and fixed underlying enum types in C.
- Key details: `A`, `B`, and `C` cover empty enum bodies and `enum : unsigned {}`.
- Integration/risk/study notes: feature-warning gating under `-fms-extensions`.

## `sources/llvm-project/clang/test/Parser/ms-if-exists.c`
- Purpose: positive parsing test for Microsoft `__if_exists` / `__if_not_exists` in C mode.
- Key details: checks statement blocks, no-scope behavior for declarations inside the construct, top-level forms, initializer-list usage, and nested forms. Dead branches intentionally contain nonsense that must be ignored.
- Integration/risk/study notes: parser must conditionally skip inactive branches without creating extra scope.

## `sources/llvm-project/clang/test/Parser/ms-if-exists.cpp`
- Purpose: C++ counterpart for `__if_exists`, including qualified names and class-scope use.
- Key details: uses `MayExist::Type`, top-level/class/member/init-list placements, nested `__if_exists`, and attribute rejection before `__if_exists`.
- Integration/risk/study notes: adds C++ name lookup and class-scope parsing on top of the C behavior.

## `sources/llvm-project/clang/test/Parser/ms-inline-asm-nested-braces.c`
- Purpose: error recovery for nested braces inside Microsoft inline asm blocks.
- Key details: intentionally unterminated nested asm braces in `t_fail` should produce matching-note diagnostics.
- Integration/risk/study notes: bracket matching in asm mode is the only concern.

## `sources/llvm-project/clang/test/Parser/ms-inline-asm.c`
- Purpose: broad Microsoft inline asm parsing coverage.
- Key details: tests single-line and block asm, macros, segment references, nested asm blocks, comments, label lookup, invalid tokens, `offset`, bit-field operands, and a final malformed nested asm recovery case.
- Integration/risk/study notes: this is one of the more complete asm parser tests; key risks are tokenization differences from normal C and operand semantic validation.

## `sources/llvm-project/clang/test/Parser/ms-seh.c`
- Purpose: parses Microsoft SEH constructs `__try`, `__except`, and `__finally`, focusing on missing-block diagnostics.
- Key details: `f`, `g`, and `h` ensure bodies must be compound statements and that a `__try` must be followed by either `__except` or `__finally`.
- Integration/risk/study notes: parser must treat SEH as statement syntax, not ordinary identifiers/attributes.

## `sources/llvm-project/clang/test/Parser/namelookup-anonymous-struct.c`
- Purpose: verifies anonymous-struct members are not visible during parsing of later fields within the same containing struct.
- Key details: `int arr[sizeof(x)];` must fail because `x` from the anonymous member struct is not yet in scope for that declarator.
- Integration/risk/study notes: subtle name-lookup timing test.

## `sources/llvm-project/clang/test/Parser/namelookup-bug-1.c`
- Purpose: regression that a typedef name and an incomplete `struct` tag with the same identifier coexist correctly.
- Key details: `typedef int Object;`, `struct Object *pp;`, and `Object staticObject1;` should all parse with no diagnostics.
- Integration/risk/study notes: classic C tag vs ordinary identifier namespace separation.

## `sources/llvm-project/clang/test/Parser/namelookup-bug-2.c`
- Purpose: similar namespace-separation regression, extended with inner struct tags and a label named like the typedef.
- Key details: outer and inner `struct Object` tags coexist with typedef `Object`, and `Object:` is a label while `Object a;` still names the typedef.
- Integration/risk/study notes: useful for label/tag/typedef namespace distinctions.

## `sources/llvm-project/clang/test/Parser/namespace-alias-attr.cpp`
- Purpose: ensures attributes are not allowed on namespace aliases.
- Key details: `namespace B __attribute__((static)) = A;` is rejected directly.
- Integration/risk/study notes: tiny declaration-placement rule.

## `sources/llvm-project/clang/test/Parser/namespace-attributes.cpp`
- Purpose: exhaustively tests where GNU and C++11 attributes may appear on namespace definitions.
- Key details: plain namespaces accept some prefix forms, reject suffix or mixed misplaced forms, and nested namespace definitions `A::B` reject attributes entirely. Several permutations exist only to pin down parser placement rules.
- Integration/risk/study notes: strong grammar file for attribute-slot handling around namespace syntax.

## `sources/llvm-project/clang/test/Parser/namespaces.cpp`
- Purpose: parser restrictions on namespace definitions and aliases in invalid scopes/contexts.
- Key details: defining a namespace inside a function is rejected; anonymous namespace alias without identifier is rejected; namespace definition inside a GNU statement expression in a member initializer also errors.
- Integration/risk/study notes: small but useful for scope legality of namespace grammar.

## `sources/llvm-project/clang/test/Parser/nested_blocks_overflow.cpp`
- Purpose: stress test for function-scope depth limits with deeply nested Blocks literals.
- Key details: massive nested `^(...)` structure compiles below the limit; enabling `FAIL` adds one more nesting layer and FileCheck expects `function scope depth exceeded maximum of 127`.
- Integration/risk/study notes: parser recursion guard, especially for Apple Blocks syntax.

## `sources/llvm-project/clang/test/Parser/nested_function_prototype_overflow.cpp`
- Purpose: analogous depth-limit stress test for nested function-pointer prototype declarators.
- Key details: very deep `void (*f)(...)` nesting passes normally; `FAIL` inserts one extra layer to trigger the same fatal depth error.
- Integration/risk/study notes: declarator recursion limit coverage.

## `sources/llvm-project/clang/test/Parser/nested_lambda_overflow.cpp`
- Purpose: depth-limit stress test using deeply nested lambdas instead of Blocks.
- Key details: structure mirrors the Blocks file with `[](...)` nests; `FAIL` crosses the maximum function-scope depth.
- Integration/risk/study notes: important because lambdas create nested function-like scopes through standard C++ syntax.

## `sources/llvm-project/clang/test/Parser/no-gnu-inline-asm.c`
- Purpose: verifies GNU inline asm is rejected under `-fno-gnu-inline-asm` while asm labels remain allowed.
- Key details: top-level `asm`, statement asm, and `asm volatile` all error; `__asm("__foo_func")` on a declaration and `asm("bar1")` label syntax are accepted. Empty/whitespace asm strings are also allowed.
- Integration/risk/study notes: distinguishes GNU asm statements from asm labels.

## `sources/llvm-project/clang/test/Parser/nullability.c`
- Purpose: feature/extension checks for `_Nonnull` parsing in C.
- Key details: `_Nonnull int *ptr;` warns as a Clang extension unless the diagnostic is suppressed with pragmas; `__has_feature`/`__has_extension` macros for nullability and nullability-on-arrays are validated.
- Integration/risk/study notes: mostly parser feature exposure and diagnostic control.

## `sources/llvm-project/clang/test/Parser/objcxx11-invalid-lambda.cpp`
- Purpose: Objective-C++ recovery test for malformed lambda capture syntax.
- Key details: capture list with `bar(` and undeclared `foo_undeclared()` should produce balanced-paren notes, a C++14 capture-extension warning, and parse failures at the lambda close.
- Integration/risk/study notes: mixed ObjC++ + lambda parsing edge case.

## `sources/llvm-project/clang/test/Parser/offsetof.c`
- Purpose: parser recovery for malformed `__builtin_offsetof` member designators.
- Key details: missing `)` after `x` and invalid `x->b` designator both produce matching-paren diagnostics.
- Integration/risk/study notes: narrow builtin-syntax test.

## `sources/llvm-project/clang/test/Parser/p10-vector-bool-128.c`
- Purpose: positive parse test for Power10 `vector bool __int128` spellings.
- Key details: covers both `__vector` and bare `vector`, with and without explicit `__bool`, under targets/features that support the type.
- Integration/risk/study notes: target-specific type spelling acceptance.

## `sources/llvm-project/clang/test/Parser/parenthesis-balance.cpp`
- Purpose: regression ensuring declarations in `if`/`while`/`for` conditions do not leak unmatched-paren state into later code.
- Key details: first trio errors on undeclared `bar`, second trio succeeds after declaring `bar`.
- Integration/risk/study notes: simple but good for parser state reset around condition declarations.

## `sources/llvm-project/clang/test/Parser/parmvardecl_conversion.c`
- Purpose: verifies array parameters are converted to pointer parameters in function scope.
- Key details: `void f (int p[]) { p++; }` must parse and type-check with no diagnostics.
- Integration/risk/study notes: baseline parameter adjustment behavior.

## `sources/llvm-project/clang/test/Parser/parser_overflow.c`
- Purpose: bracket-nesting limit stress test.
- Key details: `HUGE` produces an enormous nested-brace expression to trigger default overflow; non-`HUGE` path uses 300 levels to test `-fbracket-depth` behavior around 299/300. FileCheck matches the fatal nesting-level diagnostic and note about `-fbracket-depth=N`.
- Integration/risk/study notes: core parser recursion-limit enforcement.

## `sources/llvm-project/clang/test/Parser/parsing-reflection-with-blocks.cpp`
- Purpose: parser acceptance test for C++26 reflection syntax `^^` when Blocks are also enabled.
- Key details: `A::operator^` coexists with reflection operands and block literals; `consteval test` uses reflection on types plus expressions like `A{}^^(int y){...}` and `1^^{...}()`.
- Integration/risk/study notes: disambiguation between reflection `^^`, operator `^`, and Blocks syntax is the main study point.

## `sources/llvm-project/clang/test/Parser/parsing-reflection.cpp`
- Purpose: basic parser/diagnostic test for reflection syntax under `-freflection`.
- Key details: accepts reflection of builtin and simple type-id forms, rejects unsupported entities like `::`, variables, types, namespaces, and functions with “unknown or unimplemented reflectable entity”.
- Integration/risk/study notes: early-stage feature parsing; semantics are intentionally minimal.

## `sources/llvm-project/clang/test/Parser/pointer-arithmetic.c`
- Purpose: baseline semantic coverage for legal and illegal pointer arithmetic.
- Key details: accepts pointer plus/minus integer and pointer subtraction; rejects pointer+pointer and integer-pointer subtraction.
- Integration/risk/study notes: small semantic sanity file.

## `sources/llvm-project/clang/test/Parser/pointer_promotion.c`
- Purpose: warnings for comparisons between distinct pointer types and pointer/integer mixes.
- Key details: compares `int*`, `char*`, unrelated struct pointers, and integers with both relational and equality operators.
- Integration/risk/study notes: basic type-check diagnostics after ordinary expression parsing.

## `sources/llvm-project/clang/test/Parser/pragma-attribute-context.cpp`
- Purpose: validates `#pragma clang attribute` context propagation and illegality inside struct declarations.
- Key details: macros push/pop an availability attribute inside `extern "C"` and nested namespaces; later uses of `f`, `g`, and `h` warn for unavailable calls. `BEGIN_PRAGMA` inside `struct InStruct` is rejected.
- Integration/risk/study notes: tests pragma scoping across declaration contexts and attribute application to following declarations.

## `sources/llvm-project/clang/test/Parser/pragma-attribute-declspec.cpp`
- Purpose: `#pragma clang attribute` coverage for `__declspec` attributes in MS mode.
- Key details: `dllexport` on functions is accepted; conflicting `dllexport, dllimport` parses; unsupported `align` is rejected; empty `__declspec()` is a no-op.
- Integration/risk/study notes: integration point between generic pragma attribute machinery and MS attribute parsing.

## `sources/llvm-project/clang/test/Parser/pragma-attribute.cpp`
- Purpose: exhaustive syntax/semantic test matrix for `#pragma clang attribute`.
- Key details: covers valid push/pop with GNU and C++11 attributes, malformed commas and `apply_to` syntax, subject matcher grammar (`any`, `variable(...)`, `unless(...)`), duplicate subject matchers, unsupported attributes/subjects, `_Pragma` forms, nested attribute lists, and unterminated push handling at EOF.
- Integration/risk/study notes: this is a major parser contract file for pragma-attribute grammar. Risks center on matcher subgrammar, attribute subject validation, and push/pop stack consistency.

## `sources/llvm-project/clang/test/Parser/pragma-export.c`
- Purpose: syntax diagnostics for z/OS `#pragma export` in C.
- Key details: missing parens, empty arguments, malformed identifiers, namespace-like tokens, valid `#pragma export(x)`, and invalid function-call forms are covered.
- Integration/risk/study notes: target-specific pragma parser.

## `sources/llvm-project/clang/test/Parser/pragma-export.cpp`
- Purpose: C++ version of `#pragma export` syntax checks.
- Key details: accepts `i`, rejects empty/missing argument forms, rejects `S::i`, and malformed overloaded function spellings.
- Integration/risk/study notes: highlights that qualified names are not accepted here.

## `sources/llvm-project/clang/test/Parser/pragma-fenv_access-ms.c`
- Purpose: Microsoft-style `#pragma fenv_access` syntax and scope restrictions.
- Key details: accepts `(on)`/`(off)`; warns on missing parens, malformed bodies, extra trailing tokens; inside a function it is only legal at compound-statement start.
- Integration/risk/study notes: pragma parser plus placement rules.

## `sources/llvm-project/clang/test/Parser/pragma-fenv_access.c`
- Purpose: tests standard `#pragma STDC FENV_ACCESS` parsing plus constant-expression consequences under strict FP modes.
- Key details: invalid pragma argument warning, placement error inside a non-leading statement, and then file-scope `ON` mode affecting whether floating computations can appear in integer constant expressions. C and C++ modes are both covered, with optional experimental interpreter runs.
- Integration/risk/study notes: mixes pragma parsing with constant-evaluation policy; valuable for understanding how parser-set FP state feeds later semantic checks.

## `sources/llvm-project/clang/test/Parser/pragma-fenv_round.c`
- Purpose: syntax and support diagnostics for `#pragma STDC FENV_ROUND`.
- Key details: invalid `ON` mode warns, function-scope placement errors, and a warning notes the pragma is unsupported even when syntactically recognized.
- Integration/risk/study notes: mostly pragma acceptance + ignored-pragmas behavior.

## `sources/llvm-project/clang/test/Parser/pragma-fp-contract.c`
- Purpose: tests `#pragma STDC FP_CONTRACT` and `#pragma clang fp` placement and argument validation in C.
- Key details: rejects pragmas inside non-leading function statements and within struct/union declarations; checks invalid `reassociate(fast)` / `reciprocal(fast)` arguments and same placement restrictions for `#pragma clang fp`.
- Integration/risk/study notes: pragma scope and option parsing are the focus.

## `sources/llvm-project/clang/test/Parser/pragma-fp-contract.cpp`
- Purpose: C++ counterpart for `FP_CONTRACT` placement rules.
- Key details: same function/struct/union cases as C plus an added class-scope rejection.
- Integration/risk/study notes: confirms class declarations follow the same pragma restrictions.

## `sources/llvm-project/clang/test/Parser/pragma-fp-warn.c`
- Purpose: target-support warning test for FP-related pragmas.
- Key details: on unsupported targets, `#pragma float_control`, `#pragma STDC FENV_ACCESS`, and `#pragma STDC FENV_ROUND` must warn as ignored; on supported targets (`EXPOK`) there are no diagnostics.
- Integration/risk/study notes: target gating rather than syntax.

## `sources/llvm-project/clang/test/Parser/pragma-fp.cpp`
- Purpose: parser diagnostics for `#pragma clang fp` option syntax.
- Key details: covers missing option, invalid option names, missing/invalid parens and arguments, extra trailing tokens, placement inside a loop body, invalid `exceptions(on)`, and one valid compound pragma with multiple options.
- Integration/risk/study notes: concise reference for accepted `contract`, `reassociate`, `reciprocal`, and `exceptions` subgrammar.

## `sources/llvm-project/clang/test/Parser/pragma-loop-safety.cpp`
- Purpose: tests `assume_safety` arguments for `#pragma clang loop` vectorize/interleave hints.
- Key details: valid uses on `while` loops, malformed/missing `)` cases, invalid hint kinds for `unroll`/`distribute`, and duplicate directive conflicts.
- Integration/risk/study notes: a smaller specialized subset of loop pragma parsing focused on the `assume_safety` token.

## `sources/llvm-project/clang/test/Parser/pragma-loop-vectorize.cpp`
- Purpose: malformed `vectorize_width` pragma recovery.
- Key details: `vectorize_width(4,8,16)` should emit the specific “loop hint malformed” diagnostic and an extra-tokens warning.
- Integration/risk/study notes: single regression for a common malformed width form.

## `sources/llvm-project/clang/test/Parser/pragma-loop.cpp`
- Purpose: the main parser/semantic testbed for `#pragma clang loop`.
- Key details: covers valid hints (`vectorize`, `interleave`, `unroll`, `pipeline`, `distribute`, `vectorize_predicate`, widths/counts), template/non-type arguments, invalid/missing arguments, integral constant evaluation, duplicate/incompatible hints, malformed expressions, out-of-place pragmas, and extra token handling.
- Integration/risk/study notes: this is a key integration file between pragma parsing, constant-evaluation, template instantiation, and loop-following statement attachment.

## `sources/llvm-project/clang/test/Parser/pragma-optimize-diagnostics.cpp`
- Purpose: diagnostics for `#pragma clang optimize`.
- Key details: accepts `on`/`off`, rejects extra arguments, wrong arguments, and missing arguments; also checks macro-driven forms and `_Pragma` equivalents.
- Integration/risk/study notes: simple pragma option parser coverage.

## `sources/llvm-project/clang/test/Parser/pragma-options.c`
- Purpose: syntax coverage for classic Apple `#pragma options align` / `#pragma align`.
- Key details: missing pieces and invalid alignment options warn; accepted values are `natural`, `reset`, `mac68k`, and `power`. A nested struct test ensures the pragma can appear inside a struct and affect following layout declarations syntactically.
- Integration/risk/study notes: old target-specific pragma grammar.

## `sources/llvm-project/clang/test/Parser/pragma-options.cpp`
- Purpose: C++ smoke test for `#pragma options align` inside a class.
- Key details: `expected-no-diagnostics` confirms the pragma is accepted in that declaration context.
- Integration/risk/study notes: narrow compatibility test.

## `sources/llvm-project/clang/test/Parser/pragma-pack.c`
- Purpose: syntax and recovery coverage for `#pragma pack`.
- Key details: tests bare/malformed forms, `push`/`pop`, named stack entries, numeric alignments, `_Pragma` variants, and a struct with internal `#pragma pack(1)` / reset. Also includes `_Pragma("pack(push, 1)")` around a struct definition.
- Integration/risk/study notes: pragma parser with stack-manipulation syntax is the core concern.

## `sources/llvm-project/clang/test/Parser/pragma-pipeline.cpp`
- Purpose: specialized `#pragma clang loop pipeline` and `pipeline_initiation_interval` parser checks.
- Key details: valid disable/interval cases, malformed parens, invalid `enable`/`error` tokens, undeclared identifier in interval, and loop-following behavior.
- Integration/risk/study notes: complements the larger loop pragma file for pipeline-specific grammar.

## `sources/llvm-project/clang/test/Parser/pragma-unroll-and-jam.cpp`
- Purpose: parsing and conflict diagnostics for `#pragma unroll_and_jam` / `#pragma nounroll_and_jam`.
- Key details: valid bare/numeric uses, malformed/missing arguments, extra-token warnings, non-loop-following errors, conflicts with `nounroll_and_jam`, coexistence with regular `#pragma unroll`, and explicit rejection of `#pragma clang loop unroll_and_jam`.
- Integration/risk/study notes: keeps standalone unroll-and-jam pragmas separate from generic `clang loop` grammar.

## `sources/llvm-project/clang/test/Parser/pragma-unroll.cpp`
- Purpose: parser/semantic coverage for `#pragma unroll`, `#pragma nounroll`, and their interaction with `#pragma clang loop unroll`.
- Key details: valid numeric/bare forms, malformed expressions, zero/large values, non-loop-following errors, conflicts and duplicates across pragma families, and template-dependent unroll counts. Also includes GCC spelling inside a template.
- Integration/risk/study notes: core unroll pragma attachment/conflict logic lives here.

## `sources/llvm-project/clang/test/Parser/pragma-visibility.c`
- Purpose: syntax diagnostics for `#pragma GCC visibility`.
- Key details: malformed `foo`, extra tokens after `pop`, missing parens, missing identifiers, missing `)`, and valid `push(hidden)` / `pop`.
- Integration/risk/study notes: target-independent visibility pragma grammar test.

## `sources/llvm-project/clang/test/Parser/pragma-visibility2.c`
- Purpose: codegen-facing check that `#pragma GCC visibility` affects symbol visibility.
- Key details: `v1` and `v3` should be emitted as hidden globals, while `v2` remains default; macro `push(foo)` is intentionally irrelevant to the pragma keyword.
- Integration/risk/study notes: integrates parser pragma state with LLVM IR emission.

## `sources/llvm-project/clang/test/Parser/pragma-weak.c`
- Purpose: syntax and placement diagnostics for `#pragma weak`.
- Key details: missing identifiers, alias forms, extra tokens, undeclared weak aliases, and importantly that pragmas are not statements inside `if`, `switch`, or after labels.
- Integration/risk/study notes: parser must not treat pragmas as satisfying statement requirements.

## `sources/llvm-project/clang/test/Parser/promote_types_in_proto.c`
- Purpose: checks array/function type adjustment in prototypes and calls.
- Key details: `functionPromotion` takes a function parameter whose own parameter is `char *const []`; `arrayPromotion` takes `char * const argv[]`; `whatever` passes both array and function names through adjusted types.
- Integration/risk/study notes: declarator normalization sanity file.

## `sources/llvm-project/clang/test/Parser/ptrauth-qualifier.c`
- Purpose: parser diagnostics for `__ptrauth` qualifier syntax.
- Key details: a valid one-argument qualifier on `int *`, then invalid missing-paren, empty-arg, and too-many-arg forms; `VALID_DATA_KEY` is target-gated through `__aarch64__`.
- Integration/risk/study notes: new qualifier syntax with arity checking and target assumptions.

## `sources/llvm-project/clang/test/Parser/recovery-after-expected-unqualified-id.cpp`
- Purpose: confirms parser recovers after an initial top-level “expected unqualified-id” error.
- Key details: after the bad `3.2`, an `extern "C"` block and a later `Int foo();` must still parse correctly.
- Integration/risk/study notes: minimal recovery-quality regression.

## `sources/llvm-project/clang/test/Parser/recovery.c`
- Purpose: broad C parser recovery regression file spanning literals, varargs identifiers, stray braces, bad member access, missing semicolons, invalid declarators, incomplete types, and typo suggestions.
- Key details: many historical PR cases are preserved; several later declarations intentionally rely on earlier symbols still being present after recovery (`a`, `forward`, macros `VALUE*`). Bad expressions inside `if`, initializers, and declarations check that statement/block structure survives.
- Integration/risk/study notes: one of the central recovery stress files for C mode.

## `sources/llvm-project/clang/test/Parser/recovery.cpp`
- Purpose: extensive C++ parser recovery and typo-fix testbed.
- Key details: covers garbage tokens, inline namespace reopening, typoed `extern`, broken class definitions, missing semicolons after class/enum/union/template declarations, invalid `::` after non-scoped enumerators/values, malformed nested-name specifiers, anonymous/global-scope specifier errors, and more recent GH regressions around trailing commas in calls/initializers.
- Integration/risk/study notes: major recovery corpus; useful for studying how Clang keeps scopes, templates, and typo correction stable after syntax damage.

## `sources/llvm-project/clang/test/Parser/recursion-limits.cpp`
- Purpose: no-diagnostic test for many nested class declarations, ensuring ordinary deep class member lists do not hit recursion limits.
- Key details: `outer` contains 256 inner class declarations.
- Integration/risk/study notes: complements overflow tests by pinning a depth that should remain supported.

## `sources/llvm-project/clang/test/Parser/sizeof-missing-parens.c`
- Purpose: ensures `sizeof int` in call arguments is diagnosed consistently, including through a macro.
- Key details: direct `Foo(sizeof int);` and macro-expanded `Bar(sizeof int);` both require parentheses around the type name.
- Integration/risk/study notes: small parser + macro expansion consistency check.

## `sources/llvm-project/clang/test/Parser/skip-function-bodies.h`
- Purpose: trivial header with one function body, likely used by other tests exercising body-skipping.
- Key details: `header1` just returns its parameter.
- Integration/risk/study notes: no standalone diagnostics here; the file’s value is as simple parseable input for skip-body machinery elsewhere.

## `sources/llvm-project/clang/test/Parser/slh-asm-goto-no-warn.cpp`
- Purpose: confirms `-Wno-slh-asm-goto` suppresses the speculative-load-hardening warning for `asm goto`.
- Key details: a single `__asm goto` in `f` should produce no diagnostics under `-mspeculative-load-hardening`.
- Integration/risk/study notes: warning-control regression.

## `sources/llvm-project/clang/test/Parser/slh-asm-goto.cpp`
- Purpose: baseline warning test for `asm goto` under speculative load hardening.
- Key details: same construct as above, but expects the warning that SLH does not protect such functions.
- Integration/risk/study notes: warning emission policy check.

## `sources/llvm-project/clang/test/Parser/statements.c`
- Purpose: general C statement parser and warning coverage.
- Key details: exercises empty/null statements, nested loops/switches, empty-body `if` warnings, declaration handling, broken `do`/`return`/expression statements, and C23 attribute declarations in selection/iteration statements. `test9` intentionally mixes comma expressions and block starts to verify recovery.
- Integration/risk/study notes: good broad statement grammar file, especially around semicolon-sensitive recovery.

## `sources/llvm-project/clang/test/Parser/static_assert.c`
- Purpose: cross-language, cross-standard diagnostics for `static_assert` / `_Static_assert`, especially the no-message form.
- Key details: C mode optionally tests C++ spelling under `TEST_SPELLING`; `_Static_assert(1, "")` is an extension in older modes; `_Static_assert(1)` triggers extension or compatibility warnings depending on C99/C17/C2x/C++98/C++17 and MS compatibility.
- Integration/risk/study notes: diagnostic matrix file rather than syntax complexity; useful for standard-version policy.

## `sources/llvm-project/clang/test/Parser/static_assert.cpp`
- Purpose: malformed `static_assert` syntax recovery.
- Key details: bad token concatenation `""1`, stray `;` before `)`, and missing closing `)` at EOF all test precise delimiter diagnostics.
- Integration/risk/study notes: small parser recovery case.

## `sources/llvm-project/clang/test/Parser/stmt-attributes.c`
- Purpose: comprehensive test for GNU statement attributes in C.
- Key details: valid placements include compound statements, control statements, labels, `goto`, `return`, and switch labels; many attributes are then rejected as inapplicable to statements (`noreturn`, `unused`, `visibility`, `carries_dependency`, etc.). `nomerge` is also tested on statements, variables, function pointers, and invalid label usage.
- Integration/risk/study notes: key file for statement-attribute applicability rules and parsing of attribute-prefixed statements.

## `sources/llvm-project/clang/test/Parser/stmt-attributes.cpp`
- Purpose: C++ counterpart for statement attributes, especially `nomerge`.
- Key details: rejects `nomerge` on a class template, accepts it on a member call and a lambda expression statement, and allows empty attribute lists on a `try` block.
- Integration/risk/study notes: confirms statement attributes compose with C++ expressions and exceptions syntax.

## `sources/llvm-project/clang/test/Parser/struct-recursion.c`
- Purpose: positive test for mutually recursive struct declarations.
- Key details: `struct s1` and `struct s2` point to each other; later global objects confirm both become complete.
- Integration/risk/study notes: baseline completeness/forward-declaration behavior.

## `sources/llvm-project/clang/test/Parser/switch-recovery.cpp`
- Purpose: extensive switch/case/default recovery diagnostics in C++.
- Key details: covers missing `case`/`default` colons, stray labels inside switches, enum switch warnings, case-expression typos, label-at-end extension warnings, broken switch conditions, nested constructs, and macro-induced bad case syntax. Template-dependent cases and later GH regressions are included.
- Integration/risk/study notes: core file for switch-label parsing and for turning colon-related ambiguities into actionable diagnostics.

## `sources/llvm-project/clang/test/Parser/switch-typo-correction.cpp`
- Purpose: regression that typo correction in a `switch` condition does not crash or misfire.
- Key details: three different `xxx` declarations exist in namespaces, but unqualified `switch (xxx)` still diagnoses undeclared identifier.
- Integration/risk/study notes: very small typo-correction safeguard.

## `sources/llvm-project/clang/test/Parser/top-level-semi-cxx0x.cpp`
- Purpose: confirms extra top-level semicolons are acceptable in C++11 pedantic mode.
- Key details: contains ordinary function declarations/definitions plus lone semicolons at file and namespace scope with `expected-no-diagnostics`.
- Integration/risk/study notes: baseline top-level grammar allowance.

## `sources/llvm-project/clang/test/Parser/traditional_arg_scope.c`
- Purpose: K&R argument-scope regression.
- Key details: `x(a)` returns `a`, while `y(b)` returning `a` correctly errors because `a` is not in scope; `a(a)` is a PR2332 regression ensuring self-named K&R parameters work.
- Integration/risk/study notes: legacy function-definition scope rules.

## `sources/llvm-project/clang/test/Parser/typeof.c`
- Purpose: parser diagnostics for GNU `typeof` syntax and misuse.
- Key details: rejects combining `typeof` with other type specifiers improperly, malformed declarations like `short TInt eee`, illegal `void` arrays, broken `typeof(void ary[7])`, and accepts `typeof(TInt)` / `__typeof__(a)` usage. `const typeof (*pi)` is a particularly odd declaration form.
- Integration/risk/study notes: important for GNU-extension declarator grammar and recovery.

## `sources/llvm-project/clang/test/Parser/types.c`
- Purpose: basic sanity for type/identifier namespace shadowing.
- Key details: typedef `X` is reused as a struct member name; typedef `foo` is shadowed by a local variable `foo *foo;` and member access still works.
- Integration/risk/study notes: small namespace and shadowing behavior test.

## `sources/llvm-project/clang/test/Parser/using-if-exists-attr.cpp`
- Purpose: parsing/diagnostics for `using_if_exists` attributes on using-declarations.
- Key details: tests GNU and C++11 attribute spellings before/after individual using declarators, multi-declarator forms, namespace and base-class members, and behavior when the referenced name does not exist.
- Integration/risk/study notes: attribute placement on using-declarations is the core issue; warnings emphasize non-standard placement.

## `sources/llvm-project/clang/test/Parser/using-template.cpp`
- Purpose: ensures `template` is rejected after `using`.
- Key details: covers class-scope using-declarations, `using namespace`, nested repeated `template`, and alias-template declarations. Diagnostics consistently say the `template` keyword is not permitted after `using`.
- Integration/risk/study notes: narrow grammar rejection test.

## `sources/llvm-project/clang/test/Parser/vsx.c`
- Purpose: positive/negative parsing of VSX vector element types.
- Key details: `vector double` is accepted; `vector long double` and `__vector long double` are rejected.
- Integration/risk/study notes: target-specific type spelling validation.

## `sources/llvm-project/clang/test/Parser/warn-dangling-else.cpp`
- Purpose: warning coverage for ambiguous dangling `else` constructs.
- Key details: many nested `if` with `while`/`switch`/`for` combinations should warn, while explicitly braced or otherwise unambiguous forms should not. Macro `FOO(X)` checks a realistic no-warning macro pattern.
- Integration/risk/study notes: diagnostic heuristic quality rather than parse acceptance.

## `sources/llvm-project/clang/test/Parser/warn-misleading-indentation-fix.cpp`
- Purpose: regression that `-Wmisleading-indentation` does not crash on a one-line `for` with an empty body.
- Key details: no `-verify`; the file is intentionally minimal and line-sensitive.
- Integration/risk/study notes: crash-prevention only.

## `sources/llvm-project/clang/test/Parser/warn-misleading-indentation.cpp`
- Purpose: large warning-quality suite for `-Wmisleading-indentation` in C and C++.
- Key details: tests `if`/`else`/`for`/`while`, `if constexpr`, labels, tabs with different `-ftabstop` settings, macros, returns/gotos, and cases that should not warn. `WITH_WARN`, `CXX17`, and `TAB_SIZE` control the expected diagnostics.
- Integration/risk/study notes: heavily heuristic; useful for studying how indentation-based warnings interact with actual parse tree structure.

## `sources/llvm-project/clang/test/Parser/wasm-funcref.c`
- Purpose: parse-time target gating for WebAssembly `__funcref`.
- Key details: on a PowerPC triple, typedefs using `__funcref` must error immediately as invalid outside WebAssembly.
- Integration/risk/study notes: target-specific keyword rejection.

## `sources/llvm-project/clang/test/Parser/while-loop-outside-function.c`
- Purpose: rejects `while` statements at file scope in C.
- Key details: tests braced, unbraced, and semicolon-only forms, plus confirms `while` works inside a real function and that an unrelated conflicting function declaration still diagnoses separately.
- Integration/risk/study notes: top-level statement rejection and recovery.

## `sources/llvm-project/clang/test/Parser/while-loop-outside-function.cpp`
- Purpose: C++ counterpart for file-scope/class-scope `while` misuse.
- Key details: file-scope `while`, `do`/`while`, and a `while` inside a class body are all rejected; `someFunction` and `some_fn` show legal in-function use.
- Integration/risk/study notes: reinforces declaration-vs-statement boundaries in C++ grammar.

## `sources/llvm-project/clang/test/Parser/x64-windows-calling-convention-handling.c`
- Purpose: confirms x64 Windows-family targets accept `__cdecl` and `__stdcall` spellings without diagnostics.
- Key details: simple definitions on Win64, MinGW64, and Cygwin64 triples.
- Integration/risk/study notes: calling-convention normalization on ABIs where conventions collapse.

## `sources/llvm-project/clang/test/ParserHLSL/hlsl_groupshared.cpp`
- Purpose: negative parser tests for HLSL-specific `groupshared` when not parsed as valid HLSL storage-class syntax here.
- Key details: `extern groupshared float f`, `extern float groupshared f2`, attribute-adjacent use, and `float groupshared const f4` all expect declaration-specifier errors.
- Integration/risk/study notes: ensures `groupshared` is not accidentally treated as a normal C++ type or storage-class in unsupported contexts.

## `sources/llvm-project/clang/test/ParserHLSL/hlsl_parameter_modifiers.cpp`
- Purpose: negative parser tests for HLSL parameter modifiers `in`, `out`, `inout`.
- Key details: combinations like `in out float`, repeated modifiers, modifier-only parameters, and template-parameter shadowing all diagnose unknown type names / unmatched parens.
- Integration/risk/study notes: protects the non-HLSL parser from misinterpreting these tokens as ordinary types.

## `sources/llvm-project/clang/test/ParserHLSL/lit.local.cfg`
- Purpose: local lit configuration for ParserHLSL tests.
- Key details: sets `config.suffixes = [".hlsl"]`.
- Integration/risk/study notes: minimal harness config; important only for file discovery in the test suite.

## `sources/llvm-project/clang/test/ParserOpenACC/disabled.c`
- Purpose: checks the warning shown when OpenACC pragmas appear without OpenACC support enabled.
- Key details: `#pragma acc foo bar baz blitz.` yields `-Wsource-uses-openacc` warning.
- Integration/risk/study notes: feature-detection warning path.

## `sources/llvm-project/clang/test/ParserOpenACC/extensions.c`
- Purpose: parser handling of unsupported OpenACC extension clauses named `__extension`.
- Key details: several syntactic shapes of `__extension` after a `parallel` construct should warn but still build AST nodes for surrounding valid clauses where recovery is possible; malformed parens show where recovery stops. FileCheck inspects AST structure.
- Integration/risk/study notes: OpenACC clause parser recovery and clause-skipping behavior are the main focus.

## `sources/llvm-project/clang/test/ParserOpenACC/gh197858.cpp`
- Purpose: regression ensuring ordinary C++ parsing still occurs inside OpenACC-associated statements.
- Key details: `using i;`, `using j;`, `using k;` under `#pragma acc parallel`, `loop`, and `parallel loop` should each produce the normal “using declaration requires a qualified name”.
- Integration/risk/study notes: confirms OpenACC constructs do not suppress downstream C++ diagnostics.
