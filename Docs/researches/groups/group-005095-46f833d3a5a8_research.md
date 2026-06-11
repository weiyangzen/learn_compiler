## `sources/llvm-project/clang/test/CXX/drs/cwg3xx.cpp`
Purpose: large semantic regression suite for CWG issues 300-399, driven by `-verify` across C++98 through C++2c. It exercises parsing, lookup, overload resolution, access control, template substitution, constant evaluation, linkage, destructor naming, exception matching, and version-gated DR behavior.

Important symbols/configuration: compatibility shims for `static_assert` and `__enable_constant_folding`, a local `std::enable_if`, and many per-issue namespaces (`cwg300`..`cwg399`) with `expected-*` diagnostics keyed to language modes. Builtins like `__is_trivially_constructible`, `__builtin_constant_p`, and `__is_pod` anchor implementation-specific behavior.

Dependencies/integration: relies on Clang test harness features `%clang_cc1`, `-verify-directives`, multi-prefix diagnostic expectations, and exception-enabled front-end parsing. It is a broad parser/Sema integration test rather than a focused unit, so many unrelated language subsystems are co-validated in one translation unit.

Risks/study notes: dense multi-DR packing makes failures noisy and can hide regressions behind earlier parse damage. Several `FIXME` comments document known bogus diagnostics or accepted-invalid cases, so this file also captures current implementation debt, not just standard intent. For study, group cases by subsystem: name lookup/destructor syntax (`cwg305`, `cwg399`), template dependence (`cwg314`, `cwg352`, `cwg398`), linkage (`cwg319`, `cwg341`, `cwg389`), and constant evaluation/object model (`cwg320`, `cwg367`, `cwg383`).

## `sources/llvm-project/clang/test/CXX/drs/cwg412.cpp`
Purpose: checks CWG412/LWG404/LWG2340 handling for global replacement allocation/deallocation functions being ill-formed if declared `inline`.

Important symbols/configuration: local `size_t`, stub `std::bad_alloc`, macros `NOEXCEPT` and `BAD_ALLOC` vary between pre-C++11 exception specs and modern `noexcept`. Optional sized delete coverage is gated by `__cpp_sized_deallocation`.

Dependencies/integration: pure `-verify` Sema test over all standards; no library headers are included, so it validates front-end rules with minimal scaffolding.

Risks/study notes: sensitive to platform spelling of `__SIZE_TYPE__`, already called out by FIXME. The test is narrow but ABI-relevant because replacement allocation signatures interact with runtime operator replacement rules.

## `sources/llvm-project/clang/test/CXX/drs/cwg438.cpp`
Purpose: IR/codegen test for array subscripting semantics from CWG438.

Important symbols/configuration: `cwg438::f` uses a local `long A[2]`, writes `A[0]`, then indexes again via `A[A[0]]`. FileCheck asserts the second GEP uses the loaded array element as the index.

Dependencies/integration: uses `%clang_cc1 -emit-llvm`, `llvm-cxxfilt`, and `FileCheck`; validates lowering rather than diagnostics.

Risks/study notes: fragile to IR shape changes such as extra temporaries or different GEP sequencing, though the checks are relatively targeted. Good study example of how semantic indexing rules surface as explicit load-then-GEP codegen.

## `sources/llvm-project/clang/test/CXX/drs/cwg439.cpp`
Purpose: codegen check for pointer round-tripping through `void*` and equality preservation.

Important symbols/configuration: `p1` is allocated with `new int`, cast to `void*`, then to `const int*` as `p2`; comparison `p1 == p2` should compare identical pointer values.

Dependencies/integration: LLVM IR is checked to ensure `p2` is just copied from `p1` with no adjustment before `icmp eq`.

Risks/study notes: ABI-sensitive only in the sense of pointer representation preservation. Useful as a minimal proof that Clang does not introduce spurious pointer transformations for object-pointer-to-`void*` round trips.

## `sources/llvm-project/clang/test/CXX/drs/cwg441.cpp`
Purpose: verifies static versus dynamic initialization of namespace-scope objects and resulting global ctor emission.

Important symbols/configuration: `dynamic_init` has a user-defined constructor and should be zero-initialized then dynamically initialized; `i`, `ir`, and `ip` are plain globals/reference/pointer with static initialization. FileCheck inspects globals plus `_GLOBAL__sub_I_...` and `__cxx_global_var_init`.

Dependencies/integration: codegen test tied to global initialization machinery and ctor list emission (`@llvm.global_ctors`).

Risks/study notes: backend naming conventions for synthesized init functions can be brittle across driver/codegen changes. Good study case for distinguishing constant-initializable globals from objects requiring runtime construction.

## `sources/llvm-project/clang/test/CXX/drs/cwg462.cpp`
Purpose: checks temporary lifetime/destruction order for a reference bound to `(3, A())`.

Important symbols/configuration: `NOTHROW` bridges old `throw()` and modern `noexcept(true)`. In `f`, `const A& r = (3, A());` is followed by `full_expr_fence()`, and FileCheck ensures `A::~A()` runs after the fence, at full-expression end.

Dependencies/integration: IR test for cleanup scheduling in the presence of reference binding and comma expressions.

Risks/study notes: cleanup ordering bugs are easy to regress in EH/CFG lowering. This is a compact study example for full-expression lifetime extension.

## `sources/llvm-project/clang/test/CXX/drs/cwg492.cpp`
Purpose: ensures `typeid` ignores cv-qualification on non-class types when producing RTTI objects.

Important symbols/configuration: local `std::type_info` stub with `name()`, then calls on `typeid(int)`, `typeid(const int)`, `typeid(volatile int)`, and `typeid(const volatile int)`.

Dependencies/integration: IR/FileCheck asserts all four calls target the same `@typeinfo for int` symbol, making RTTI canonicalization visible.

Risks/study notes: ABI-visible because RTTI symbol identity matters. Good small example of semantic canonicalization surfacing directly in emitted global references.

## `sources/llvm-project/clang/test/CXX/drs/cwg4xx.cpp`
Purpose: large `-verify` regression suite for CWG issues 400-499, covering lookup, access, templates, exception rules, initialization, destructor syntax, overload resolution, conditionals, `offsetof`, ADL, null pointer rules, and more across language modes.

Important symbols/configuration: compatibility `static_assert`, local `size_t`, forward-declared `std::type_info`, and dozens of issue namespaces (`cwg400`..`cwg499`). Many tests key behavior to `since-cxx11`, `since-cxx17`, or `since-cxx20`, and several use deleted functions, rvalue refs, `alignas`, `decltype`, or `nullptr`.

Dependencies/integration: heavily dependent on Clang’s `-verify` prefix machinery and front-end builtins. It spans parse/Sema/constant-eval rather than codegen.

Risks/study notes: like `cwg3xx.cpp`, this is a high-noise aggregate file with many `FIXME`s documenting accepted-invalid behavior, missing diagnostics, or wording mismatches. Study by subsystem: access/default args (`cwg401`, `cwg418`), dependent lookup/template keyword use (`cwg431`), throw/delete rules (`cwg428`, `cwg429`, `cwg479`), and name qualification/friend semantics (`cwg445`, `cwg482`, `cwg490`).

## `sources/llvm-project/clang/test/CXX/drs/cwg519.cpp`
Purpose: codegen check that null object-pointer values survive conversions through `void*` and back without transformation.

Important symbols/configuration: `a` and `w` are initialized to null, copied into `void*`/`int*`, then compared against explicit null casts.

Dependencies/integration: IR checks focus on `store ptr null`, plain loads/stores, and `icmp eq ... null`.

Risks/study notes: useful for auditing canonical null lowering. Low semantic complexity, but it guards against codegen introducing unnecessary casts or non-null sentinels.

## `sources/llvm-project/clang/test/CXX/drs/cwg563.cpp`
Purpose: AST regression for `extern "C"` linkage on a namespace-scope declaration.

Important symbols/configuration: only `extern "C" int a;` inside namespace `cwg563`, with `expected-no-diagnostics`.

Dependencies/integration: uses `-ast-dump | FileCheck` to assert the presence of a `LinkageSpecDecl` wrapping `VarDecl a`.

Risks/study notes: very stable and narrow; good study reference for how language linkage is represented in Clang AST rather than only in mangling/codegen.

## `sources/llvm-project/clang/test/CXX/drs/cwg571.cpp`
Purpose: tests that cv-qualification on a reference typedef is semantically ignored while linkage/emission remain normal.

Important symbols/configuration: `typedef int &ir;`, `const ir r = n;`, and `ir r2 = n;`; warning expected for ineffective `const`.

Dependencies/integration: codegen checks both `r` and `r2` emit as constant pointers to `n`, confirming reference globals are just bound addresses.

Risks/study notes: combines Sema warning policy with ABI-visible global representation. Good example of reference typedef normalization.

## `sources/llvm-project/clang/test/CXX/drs/cwg593.cpp`
Purpose: verifies destructor function-try-block cleanup/rethrow behavior.

Important symbols/configuration: `A::~A()` calls `f()` in `try` and `fence()` in `catch (...)`; `g` creates a temporary `A`. FileCheck expects `fence()` followed by `__cxa_rethrow()`.

Dependencies/integration: EH codegen test that touches destructor lowering and personality/runtime rethrow path.

Risks/study notes: runtime/EH-sensitive and therefore valuable for ABI-facing correctness. Good study example for destructor function-try-block lowering shape.

## `sources/llvm-project/clang/test/CXX/drs/cwg5xx.cpp`
Purpose: broad `-verify` suite for CWG issues 500-599. It stresses friend visibility, dependent lookup, escape sequences, variadics, POD/triviality-era rules, template partial ordering, ADL, delete semantics, linkage, explicit specialization syntax, and destructor pseudo-calls.

Important symbols/configuration: local `size_t` and global `operator new` declaration exist partly to suppress unsourced diagnostics. Issue namespaces (`cwg500`..`cwg599`) include many standard-version gates, especially around deleted functions, alias templates, variadics, exception specs, and C++20/23 delete wording.

Dependencies/integration: front-end-only harness with `-verify-directives`; no external headers except stubbed `std::type_info`.

Risks/study notes: extremely dense and includes partial/open/fixme-marked issues, so it encodes both intended DR behavior and current implementation compromises. High-value study slices are specialization syntax (`cwg531`), friend/operator-new lookup (`cwg553`, `cwg557`), delete semantics (`cwg573`, `cwg599`), and type/linkage edge cases (`cwg580`, `cwg585`, `cwg591`).

## `sources/llvm-project/clang/test/CXX/drs/cwg6.cpp`
Purpose: codegen and constexpr test for CWG6 around copy elision versus required parameter copies.

Important symbols/configuration: in C++11+, `Counter` counts copies through constexpr pass-by-value chains and `static_assert`s expected counts. Runtime part defines `A` with noexcept special members, inline `f(A)`, and `call()` passing an lvalue by value.

Dependencies/integration: mixes constexpr Sema with IR/FileCheck. The IR check explicitly requires a copy-ctor call before invoking `f`, documenting that Clang does not apply the proposed optimization to by-value parameter passing here.

Risks/study notes: subtle because the file intentionally distinguishes constexpr semantic copy counting from runtime codegen expectations. Useful study artifact for copy elision boundaries.

## `sources/llvm-project/clang/test/CXX/drs/cwg605.cpp`
Purpose: codegen check for linkage of explicit specialization of a `static` function template.

Important symbols/configuration: `template <class T> static T f(T t) {}` plus `template <> int f(int t) { return 0; }`, then `g` calls `f(a)`.

Dependencies/integration: FileCheck expects the specialized symbol to be emitted as `define internal`, preserving internal linkage from the primary template.

Risks/study notes: ABI/linkage relevant. Good minimal reference for how specialization inherits storage/linkage properties.

## `sources/llvm-project/clang/test/CXX/drs/cwg650.cpp`
Purpose: verifies temporary destruction order when returning a reference bound to a temporary created in a comma expression.

Important symbols/configuration: locals `Q`, `R`, `S` have destructors; `f()` returns `const S&` from `(R(), S())` with local `Q q`.

Dependencies/integration: IR checks that `S`, then `R`, then `Q` destructors are emitted in the expected order before function exit.

Risks/study notes: lifetime semantics are delicate here, and the test is intentionally skipped for C++26 because P2748R5 changes the rule space. Good study example for pre-C++26 return-lifetime edge cases.

## `sources/llvm-project/clang/test/CXX/drs/cwg653.cpp`
Purpose: codegen test for union copy assignment.

Important symbols/configuration: trivial union `U { int a; float b; }`; `f(U u)` default-assigns `v = u`.

Dependencies/integration: FileCheck expects lowering via `llvm.memcpy`, showing memberwise active-field logic is not involved for this trivial union case.

Risks/study notes: ABI/codegen relevant because trivial union assignment should map to raw storage copy. Useful baseline for trivial special member synthesis.

## `sources/llvm-project/clang/test/CXX/drs/cwg658.cpp`
Purpose: verifies `reinterpret_cast<int*>` to `char*` is emitted as a plain pointer copy.

Important symbols/configuration: single function `f(int* p1)` assigning `char* p2 = reinterpret_cast<char*>(p1);`.

Dependencies/integration: IR check ensures `%p1` is stored and loaded into `p2` unchanged, with no integer cast or adjustment.

Risks/study notes: small but ABI-adjacent; confirms same-address representation for object pointers in this case.

## `sources/llvm-project/clang/test/CXX/drs/cwg661.cpp`
Purpose: codegen check for built-in integer comparison operators.

Important symbols/configuration: `f(int a, int b)` evaluates `==`, `!=`, `<`, `<=`, `>`, `>=`.

Dependencies/integration: FileCheck looks for `icmp eq/ne/slt/sle/sgt/sge`, confirming signed integer lowering.

Risks/study notes: low-level but stable; useful as a sanity anchor when changing scalar comparison codegen.

## `sources/llvm-project/clang/test/CXX/drs/cwg672.cpp`
Purpose: validates lowering of `new A` where `A` has a nothrow constructor.

Important symbols/configuration: `NOTHROW` compatibility macro, `struct A { A() NOTHROW; }`, and `A *a = new A;`.

Dependencies/integration: IR checks allocation call to global `operator new`, constructor call, and storing the resulting pointer.

Risks/study notes: basic object-allocation pipeline test; ABI relevant because it covers new-expression sequencing.

## `sources/llvm-project/clang/test/CXX/drs/cwg6xx.cpp`
Purpose: large `-verify` suite for CWG issues 600-696, mixing numeric constant rules, friend access, rvalue refs, dependent names, `decltype`, `alignas`, `constexpr`, casts, incomplete-type restrictions, lambda capture, explicit instantiation, and overload resolution.

Important symbols/configuration: compatibility `static_assert`, local `std::type_info`/`size_t`, and issue namespaces `cwg600`..`cwg696`. Many sections are C++11+ only and heavily use modern core-language features (`nullptr`, `alignof`, lambdas, defaulted/deleted functions, trailing return types, variadics).

Dependencies/integration: pure front-end regression harness using multi-prefix `-verify`. Some tests intentionally encode current Clang diagnostics for open or partially resolved issues.

Risks/study notes: several namespaces are marked `partial`, `open`, or contain `FIXME`s, so failures may reflect ongoing standards interpretation as much as outright bugs. Study clusters: reference/rvalue rules (`cwg606`, `cwg641`, `cwg664`), dependent lookup and `typename` (`cwg666`, `cwg673`), incomplete types in type-specifiers/casts (`cwg686`), and modern constexpr/literal-type rules (`cwg644`, `cwg647`, `cwg684`).

## `sources/llvm-project/clang/test/CXX/drs/cwg722.cpp`
Purpose: AST test for how `std::nullptr_t` arguments decay through variadic calls after CWG722.

Important symbols/configuration: local alias `std::nullptr_t = decltype(nullptr)`, variadic `f(std::nullptr_t, ...)`, producer `g()`, and call site passing literal `nullptr`, variables, explicit casts, function results, and a `__builtin_bit_cast` result.

Dependencies/integration: `-ast-dump | FileCheck` validates exact AST cast nodes, especially `NullToPointer` conversions applied to varargs operands while preserving first fixed parameter as `std::nullptr_t`.

Risks/study notes: AST-shape-sensitive rather than codegen-sensitive. Good study case for Clang’s varargs conversion modeling of `nullptr_t`.

## `sources/llvm-project/clang/test/CXX/drs/cwg787.cpp`
Purpose: regression test for CWG787: a source file lacking a trailing newline is well-formed.

Important symbols/configuration: no code besides `RUN` lines and `expected-no-diagnostics`; comment explicitly states the file intentionally lacks a final newline.

Dependencies/integration: front-end smoke test across standards on an Itanium ABI triple.

Risks/study notes: editorial but important for lexer/file-buffer handling. Any tooling that auto-adds a newline would destroy the test’s purpose.
