## `sources/llvm-project/clang/test/Sema/wasm-refs-and-tables.c`
Regression test for Clang Sema rules around WebAssembly reference types and tables in C and C++; `RUN` uses `wasm32`, `+reference-types`, and separate verify prefixes for `conly`/`cpp`. Key symbols are `__externref_t` globals, zero-length static tables, `__funcref` typedefs, and `func()` covering address-taking, `sizeof`/`_Alignof`, varargs, parameters, returns, comparisons, casts, and local declarations; risk is high diagnostic brittleness because this file encodes the current ABI-facing policy that refs are sizeless, tables are only static zero-length globals, and pointers/tables are intentionally restricted.

## `sources/llvm-project/clang/test/Sema/wchar.c`
Validates target-dependent `wchar_t` sizing/signedness and literal typing, with a second `RUN` forcing `-fwchar-type=short -fno-signed-wchar`. Important configuration is the macro ladder that derives `WCHAR_T_TYPE` from platform macros, plus `check_wchar_size` and the `foo()` initializations that distinguish wide vs narrow string literals; study note: this is a compact map of target ABI assumptions for `__WCHAR_TYPE__`, and the risk is any target-info change must keep these branches synchronized.

## `sources/llvm-project/clang/test/Sema/weak-import-on-enum.c`
Minimal no-diagnostics test ensuring `deprecated` and `weak_import` attributes can coexist on an enum under Apple triples. The only symbol is enum `A`; integration role is guarding attribute attachment/parsing on non-function declarations.

## `sources/llvm-project/clang/test/Sema/x86-attr-force-align-arg-pointer.c`
Checks placement and applicability of `force_align_arg_pointer` on i386 Darwin. It exercises valid function declarations/definitions and ignored uses on function pointer types / typedefs, while warning on a variable; risk is mostly attribute-subject matching and declaration-merging behavior.

## `sources/llvm-project/clang/test/Sema/x86-builtin-palignr.c`
Regression test for SSSE3/MMX intrinsic checking via `<tmmintrin.h>`. `test1` calls `_mm_alignr_pi8` with a non-constant shift and expects the builtin-constant diagnostic, so the dependency is intrinsic header lowering to `__builtin_ia32_psrldqi128_byteshift`.

## `sources/llvm-project/clang/test/Sema/x86-diag-excessive-regsave.c`
Tests warnings for calls from `no_caller_saved_registers` and `interrupt` functions into ordinary callees on x86_64, with variants suppressing diagnostics when `NO_CALLER_SAVED_REGS` or `GPRONLY` is active. Core symbols are `foo`, `no_caller_saved_registers`, and `interrupt`; risk is target-feature-sensitive warning gating rather than semantics.

## `sources/llvm-project/clang/test/Sema/x86-eval-method.c`
Verifies `-ffp-eval-method=source` diagnostics on 32-bit Windows when SSE is unavailable, both via command-line flag and `#pragma clang fp eval_method(source)`. `add1` and `add2` are intentionally trivial; the integration point is front-end validation of strict FP config against target capabilities.

## `sources/llvm-project/clang/test/Sema/x86-fixed-global-register.c`
Covers fixed global register variables on x86/x86_64, including register reservation features like `+reserve-r11` and `+reserve-edi`. Important symbols are the `register ... __asm__("...")` globals testing accepted register names and width matching; risk is ABI-sensitive target policy around which registers may be pinned globally.

## `sources/llvm-project/clang/test/Sema/x86-no-x87.cpp`
Regression test for disabling `long double` support on `i686` with `-target-feature -x87`; declarations alone are allowed, but definitions, calls, expressions, and field accesses that require codegen support diagnose. Important coverage includes parameter/return use, casts, assignments into structs, and the `NOERROR` mode that proves ordinary float/double paths still work.

## `sources/llvm-project/clang/test/Sema/x86_64-eval-method.c`
The x86_64 counterpart to the 32-bit FP-eval test: it checks that `#pragma clang fp eval_method(source)` warns when SSE is disabled on `x86_64-linux-gnu`. Only `add2` matters; integration role is target-feature validation for strict floating-point evaluation mode.

## `sources/llvm-project/clang/test/Sema/x86_64-linux-android.c`
ABI sanity test for Android x86_64 `long double`: size and alignment must both be 16, and AST printing must preserve an IEEE quad literal accurately. `foo = 1.0E4000L` is the interesting datum; risk is frontend/AST-print drift if target `long double` format changes.

## `sources/llvm-project/clang/test/Sema/x86_64-no-x87.cpp`
Same shape as the i686 no-x87 test, but for `x86_64-linux-gnu`; it confirms `long double` is rejected when x87 is disabled while plain `float`/`double` returns remain fine on x86_64. The study point is that x86_64 still routes non-`long double` scalar FP without x87.

## `sources/llvm-project/clang/test/Sema/xray-always-instrument-attr.c`
Checks the GNU-style `xray_always_instrument` attribute in C: accepted on functions, warned on structs, errored if given arguments. It is a narrow parser/subject test for XRay instrumentation attributes.

## `sources/llvm-project/clang/test/Sema/xray-always-instrument-attr.cpp`
C++11 attribute spelling test for `[[clang::xray_always_instrument]]`, including use on a member function and invalid use on a struct or with arguments. Integration role mirrors the C file but exercises C++ attribute syntax.

## `sources/llvm-project/clang/test/Sema/xray-log-args-class.cpp`
Validates `[[clang::xray_log_args(N)]]` bounds and argument typing inside a class. `Method` shows the normal pairing with `xray_always_instrument`, while `Invalid` and `InvalidStringArg` pin diagnostic behavior.

## `sources/llvm-project/clang/test/Sema/xray-log-args-oob.c`
GNU-attribute C test for `xray_log_args`: functions accept the attribute, structs warn, and zero/negative/out-of-range counts error. The important invariant is that the argument count must be a positive in-range integer.

## `sources/llvm-project/clang/test/Sema/xray-log-args-oob.cpp`
C++ attribute-syntax counterpart to the previous file, covering the same out-of-bounds and wrong-subject cases for `[[clang::xray_log_args(...)]]`.

## `sources/llvm-project/clang/test/Sema/zero-initializer.c`
Semantic regression for `{0}` struct initialization/assignment and the interaction with `-Wmissing-field-initializers` / `-Wmissing-braces`. The nested structs `foo` through `F` encode cases where `{0}` should suppress warnings versus partial nonzero initializers that should still diagnose; study note: this test documents Clang’s special-case treatment of zero-initialization as a user-facing compatibility rule.

## `sources/llvm-project/clang/test/Sema/zero_call_used_regs.c`
Parser/semantic test for `zero_call_used_regs` attribute arguments. The macro `_zero_call_used_regs(...)` drives failure cases for arity/type and success cases for all supported strings such as `"skip"`, `"used-gpr"`, and `"all"`; risk is purely attribute option table drift.

## `sources/llvm-project/clang/test/Sema/zvector.c`
Large s390x `-fzvector` semantic matrix for vector type formation and operator rules. It defines signed/unsigned/bool vectors across element sizes, rejects unsupported bases (`long`, `float`, complex), verifies `vec_step`, then exhaustively checks assignment, casts, arithmetic, bitwise ops, shifts, and comparisons; this is ABI/tooling-relevant because it locks down Clang’s vector type system and implicit-conversion diagnostics for z/Architecture.

## `sources/llvm-project/clang/test/Sema/zvector2.c`
Follow-up z14 test that adds `vector float` support while still rejecting `_Complex float`. It mirrors the operator-coverage style of `zvector.c` for the new `ff` type, so the key integration point is target-CPU-dependent enablement of vector-float semantics.

## `sources/llvm-project/clang/test/Sema/zvk-invalid-features.c`
RISC-V vector crypto negative test: with only `+v`, calls from `<riscv_vector.h>` to `zvbb`, `zvbc`, `zvkb`, `zvkg`, `zvkned`, `zvknha`, `zvknhb`, `zvksed`, and `zvksh` builtins must error. The file is effectively a feature-gating contract for header-generated builtin wrappers.

## `sources/llvm-project/clang/test/Sema/zvk-invalid-vlen.c`
Checks that some vector crypto intrinsics also require minimum `zvl*` vector-length extensions, even when the named crypto extensions are enabled. The `vuint32mf2_t`-based calls are the key symbols; risk is mismatch between RVV type legality and builtin availability diagnostics.

## `sources/llvm-project/clang/test/Sema/zvk-invalid-zvknha.c`
Ensures enabling `+zvknha` is insufficient for the 64-bit SHA2 forms that require `zvknhb`. This is a narrow negative gate around overloaded RVV crypto builtins chosen by operand type.

## `sources/llvm-project/clang/test/Sema/zvk-target-attributes.c`
Positive test that function-level `target("arch=...")` attributes can enable RVV/Zvk features locally. `test_zvk_features` uses `arch=+zvl128b`, and `testcase1-4` show that higher-level extension sets (`+zvkn`, `+zvknc`, `+zvkned`, `+zvkng`) satisfy the same AES builtin wrapper.

## `sources/llvm-project/clang/test/SemaCUDA/Inputs/cuda-initializers.h`
Support header defining CUDA-side structs with specific initialization/destruction properties for later tests. Important symbols are the families `T`, `EC`, `ED`, `ECD`, `ETC`, `UC`, `UD`, `ECI`, `NEC`, `NED`, `NCV`, `VD`, `NCF`, `NCFS`, `UTC`, `NETC`, and aggregates/inheritance wrappers; study note: the comments are the semantic contract, especially for which constructors/destructors are considered “empty” and therefore allowed in device/shared initialization contexts.

## `sources/llvm-project/clang/test/SemaCUDA/Inputs/cuda.h`
Minimal fake CUDA/HIP runtime declarations used by Clang tests instead of real SDK headers. It defines attribute macros, `dim3`, stream/error types, launch configuration functions, and placement `new` overloads for host and device; integration role is providing just enough ABI surface for parsing and semantic analysis.

## `sources/llvm-project/clang/test/SemaCUDA/Inputs/overload.h`
Tiny helper header exposing a `__device__ int OverloadMe();` declaration and a namespace re-export. It exists so tests can treat it as a “system header” source of device overloads.

## `sources/llvm-project/clang/test/SemaCUDA/lit.local.cfg`
Local lit configuration that forbids using `%clang` driver in `SemaCUDA` tests by rewriting the substitution early. Its integration role is harness-level: keep tests on `%clang_cc1` semantics only.

## `sources/llvm-project/clang/test/SemaCXX/2008-01-11-BadWarning.cpp`
One-line regression ensuring pointer arithmetic on `void**` under `-Wall` does not spuriously warn. `f` is the sole symbol; this is diagnostic stability coverage.

## `sources/llvm-project/clang/test/SemaCXX/Float16.cpp`
Target-support test for `_Float16` in C++ across several triples. It verifies both type declaration and `F16` literal suffix acceptance when `HAVE` is defined, making it a compact map of where Clang exposes the type in Sema.

## `sources/llvm-project/clang/test/SemaCXX/GH106182.cpp`
Regression for concepts/templated requires parsing involving a template-template parameter and a constexpr constructor. `A`, the two constrained `create_unique` declarations, and explicit instantiation `create_unique<A>()` exercise overload equivalence without diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/GH156458.cpp`
Crash/fatal-error resilience test: after an intentional missing include, later malformed `using enum` declarations should not destabilize diagnostics. The file’s purpose is robustness more than semantics.

## `sources/llvm-project/clang/test/SemaCXX/GH161671.cpp`
Very large no-diagnostics reduced case around ranges/meta utilities, concepts, and overloaded operators. It stress-tests dependent type resolution, constrained aliases, iterator/sentinel concepts, and pipeable range closures; integration role is parser/Sema robustness for modern template-heavy library patterns.

## `sources/llvm-project/clang/test/SemaCXX/GH167120.cpp`
Simple namespace typo diagnostic test. `foo::typel::x` in a function template return type should diagnose the missing namespace member cleanly.

## `sources/llvm-project/clang/test/SemaCXX/GH175783.cpp`
Checks spell-checking and follow-on type diagnostics when taking `&GH175783::foo` instead of `B::foo`. Important behavior is the suggestion to `B::foo` plus the member-function-pointer incompatibility error.

## `sources/llvm-project/clang/test/SemaCXX/GH190333.cpp`
Regression for requires-clause equivalence in redeclaration checking. Two identical constrained pack-function templates `f` should be treated as redefinitions even with an overloaded `operator&&` on unrelated type `A`.

## `sources/llvm-project/clang/test/SemaCXX/GH195416.cpp`
Catches invalid qualified static member syntax and local-struct static-data-member restrictions inside a constexpr function. The key symbol is `U::S::bar`; integration role is pure semantic error coverage.

## `sources/llvm-project/clang/test/SemaCXX/GH37979.cpp`
Tests that implicit copy assignment for a struct containing `__restrict` array members is generated as an AST loop rather than early-memcpy optimization. The `FileCheck` expectations inspect the dumped implicit `operator=` body, so this is an AST/codegen-boundary regression.

## `sources/llvm-project/clang/test/SemaCXX/GH41441.cpp`
Covers value-initialization of array types with placement `new`, plus dependent `new T[n]()` use through `make_unique`. Important symbols are `f<T>()`, `f1`, `main`, `unique_ptr`, and `boro`; study note: this guards zero-initialization lowering for arrays and dependent array-new expressions.

## `sources/llvm-project/clang/test/SemaCXX/GH59446.cpp`
Namespace/template lookup and destructor-name diagnostic regression. The file intentionally mismatches `X` vs `N::X` and then uses `~X` through `x->N::X<int>::~X()`, checking both typo correction and destructor lookup notes.

## `sources/llvm-project/clang/test/SemaCXX/GH61441.cpp`
Crash-resistance test in OpenCL C++ mode: lambdas with `__fp16` and block-pointer parameters inside a template should diagnose as not allowed but not crash. `foo<true>()` and `bar()` are just instantiation triggers.

## `sources/llvm-project/clang/test/SemaCXX/GH62596.cpp`
Small no-diagnostics test for using a `static constexpr` member function as a default template argument in another member template. `foo::baz()` is the key symbol.

## `sources/llvm-project/clang/test/SemaCXX/GH63151.cpp`
Tests narrowing diagnostics when list-initializing through a constructor taking `const unsigned&`. `A a{-1}`, `A c{p}`, and `A d{0.5}` cover constant, non-constant, and floating cases; integration role is list-initialization narrowing through reference binding.

## `sources/llvm-project/clang/test/SemaCXX/GH82167.cpp`
Objective-C++/C++23 no-diagnostics regression for constexpr initialization of small array wrappers from `""` and `@encode(int)`. The two `Literal` templates ensure char-array aggregate initialization remains accepted in template instantiations.

## `sources/llvm-project/clang/test/SemaCXX/GH83461.cpp`
Friend-template and default-template-argument diagnostics test. It mixes friend function templates, friend class templates, variable templates, and aliases to ensure defaults on later parameters are rejected consistently and instantiated friend declarations surface notes correctly.

## `sources/llvm-project/clang/test/SemaCXX/GH95854.cpp`
Union default-initialization regression for `const` objects. `A` and `E` succeed because a union member has a default initializer, while `B`, `C`, and `D` fail because nested struct/union cases still lack a user-provided default constructor path.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/array-bounds-system-header.h`
System-header macro fixture for array-bounds warning suppression tests. `BAD_MACRO_1`, `BAD_MACRO_2`, `QUESTIONABLE_MACRO`, and `NOP` let consumers distinguish direct code diagnostics from system-macro expansions.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/enum-constexpr-conversion-system-header.h`
System-header fixture for `-Wenum-constexpr-conversion`: it defines `SystemEnum`, a function that performs both constexpr and non-constexpr out-of-range casts, and a macro doing the same. Integration role is checking when a system-header-originating issue still becomes a user-visible error.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/header-with-pragma-optimize-off.h`
Tiny header that opens a `#pragma clang optimize off` region without closing it. Consumers use it to test pragma state propagation across includes.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/malloc.h`
Minimal fake system `malloc` declaration with the `__malloc__` attribute, wrapped in `extern "C"`. It exists so tests can reason about allocation attributes without depending on libc headers.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/nullability-completeness.h`
Small template with an `_Nonnull` pointer member used in nullability completeness tests. The key integration role is forcing nullability diagnostics through templates.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/override-system-header.h`
System-header macro definitions that expand to `virtual` method declarations, used to test override-related warnings through macros from system headers.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/register.h`
System header with a `register` local and a statement-expression macro `to_int(x)`. It supports warning suppression / C++ compatibility tests involving deprecated `register` usage in system context.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/source-location-file.h`
Support header for source-location tests. It captures `__FILE__`, `__FILE_NAME__`, `SL::current()`, `__builtin_FILE_NAME()`, default arguments, templates, data-member initializers, and constructors, making it the core fixture for propagation rules of source-location-like builtins.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/std-compare.h`
A hand-written minimal `<compare>` model implementing `partial_ordering`, `weak_ordering`, and `strong_ordering` with the expected hidden friend operators and conversions. It is ABI/tooling-relevant for tests around `<=>` lookup because Clang expects this rough structural shape when synthesizing comparison category results.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/std-coroutine.h`
Minimal coroutine support header: `coroutine_traits`, `coroutine_handle`, `suspend_always`, and `suspend_never`, plus a couple utility types. It provides exactly the semantic surface needed for coroutine parsing and Sema without a full standard library.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/warn-new-overaligned-3.h`
Fake system `<new>` header for over-aligned allocation warnings. It defines ordinary and placement `operator new/new[]` in system-header context so tests can check whether diagnostics are suppressed or redirected appropriately.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/warn-unused-variables.h`
Header fixture for unused-variable warnings with internal-linkage types. The nested anonymous-namespace `A` and static members of `B` let consumers verify that header declarations are not spuriously warned as unused.

## `sources/llvm-project/clang/test/SemaCXX/Inputs/warn-zero-nullptr.h`
Macro-only fixture defining `NULL` and related system macros as literal zero. Tests use it to ensure zero-as-nullptr warnings behave correctly across macro provenance.

## `sources/llvm-project/clang/test/SemaCXX/MicrosoftCompatibility.cpp`
Broad Microsoft-compatibility regression suite for C++ mode, covering overload ranking, forward enum declarations, jump-over-initialization, deleted copy/copy-assign rules, missing `typename`, exception-spec mismatches, shadowing, function/object pointer conversions, and many MSVC-specific corners. Important integration points are `_MSC_VER`/`-fms-compatibility-version` gating and the expectation that Clang warns on extensions while still modeling MSVC behavior where intended.

## `sources/llvm-project/clang/test/SemaCXX/MicrosoftCompatibilityNoExceptions.cpp`
Minimal MS-compatibility no-exceptions test: `typeid(int)` should still work with a user-defined `type_info` and no diagnostics. It guards a very specific namespace/builtin interaction.

## `sources/llvm-project/clang/test/SemaCXX/MicrosoftExtensions.cpp`
Large test of `-fms-extensions` and related compatibility behavior: anonymous union/struct type declarations, `__stdcall`, `__unaligned`, fixed-underlying-type enums pre-C++11, `dllimport`/`dllexport`, pointer-to-int casts, `__declspec(property)`, `sealed`/`abstract`, and union references. It is one of the major policy files for Microsoft-specific parsing and diagnostics, so wording and mode/version gating are the main risks.

## `sources/llvm-project/clang/test/SemaCXX/MicrosoftSuper.cpp`
Focused test for `__super` lookup semantics. It covers invalid contexts, member/function/type lookup through single and multiple bases, pointer-to-member templates, dependent bases needing `typename`, and lambda limitations; study note: this encodes both extension syntax and subtle lookup behavior.

## `sources/llvm-project/clang/test/SemaCXX/P1155.cpp`
No-diagnostics regression for P1155-style implicit move in throwing, returning from conversion operators, by-value sinks, and slicing to base. The four namespaces each model a different move-preference site.

## `sources/llvm-project/clang/test/SemaCXX/P1811.cpp`
Split-file modules test ensuring a header included before or after `import M;` does not create problems when both provide the same `A` definition. Integration role is module/header interop and duplicate entity handling.

## `sources/llvm-project/clang/test/SemaCXX/P1979.cpp`
Modules regression around imports that occur textually in the global module fragment of a partition. `uses_vector.h` imports `V`, `partition.cpp` includes it before `module A:partition;`, and `interface.cpp` later fails to use `myV` until `V` is directly imported; this locks down visibility propagation rules.

## `sources/llvm-project/clang/test/SemaCXX/P2115.cpp`
Header-unit smoke test: importing `"A.h"` and `"B.h"` as module headers together should be fine. The file mainly checks the frontend pipeline for header units, not language semantics.

## `sources/llvm-project/clang/test/SemaCXX/P2615.cpp`
Simple module-interface acceptance test for `export using namespace N;` after exporting `namespace N { int x = 42; }`. It documents that exporting a using-directive is accepted here.

## `sources/llvm-project/clang/test/SemaCXX/P2788.cpp`
Partition/interface visibility test where `A.cpp` imports partition `:B` and exports `x = dimensions + 1`, while `B.cpp` defines non-exported `dimensions`. The no-diagnostics expectation captures that same-module partition state is usable when building the primary interface.

## `sources/llvm-project/clang/test/SemaCXX/P30636.cpp`
Regression for fallthrough analysis in templates: an unreachable `[[clang::fallthrough]]` in `fallthrough_template<true>` should not warn. The instantiated specialization is the trigger.

## `sources/llvm-project/clang/test/SemaCXX/PR10177.cpp`
Older template-instantiation regression involving reference NTTPs, dependent static data members, VLAs in templates, and internal-linkage explicit instantiation declarations under `CXX1Y`. Key symbols are `U<N>::a`, undefined `S<N>::kError`, and the alias/function/class templates that force instantiation timing.

## `sources/llvm-project/clang/test/SemaCXX/PR10243.cpp`
Confirms that defaulted special members do not hide the primary incomplete-type error for fields of forward-declared `S`. Each struct `T0`-`T3` isolates a different defaulted operation.

## `sources/llvm-project/clang/test/SemaCXX/PR10447.cpp`
No-diagnostics regression for struct declarations nested in `extern "C"` function declarations and later namespace lookup. It guards name injection and linkage handling rather than diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/PR10458.cpp`
C++98 compatibility warning test: `auto` in a range-based for loop over an array should produce extension warnings, not parse failures. The loop body is intentionally empty.

## `sources/llvm-project/clang/test/SemaCXX/PR11358.cpp`
Dependent nested-type lookup regression. The three namespaces ensure Clang diagnoses missing `typename` in variable declarations and `for` loop initializers when referring to `Container::iterator` / `hash_map<...>::const_iterator`.

## `sources/llvm-project/clang/test/SemaCXX/PR113855.cpp`
Designated-initializer edge case for `new U{0, .y=1}` where `U` is a union containing non-trivial member `S`. It intentionally combines the C99-extension warning with an aggregate-initializer error.

## `sources/llvm-project/clang/test/SemaCXX/PR12361.cpp`
Friend access regression involving nested private classes `F`, `F1`, and friend function declarations using those types from enclosing classes. The file ensures private nested type access is enforced consistently across friend declarations and definitions.

## `sources/llvm-project/clang/test/SemaCXX/PR12481.cpp`
Crash-resilience test for statement expressions inside template destructors and aggregate construction of a containing type. `BinaryTrie::~BinaryTrie()` contains a GNU statement expression with a static local; `FooTable* foo = new FooTable;` forces instantiation.

## `sources/llvm-project/clang/test/SemaCXX/PR12778.cpp`
Tiny semantic check that `operator delete` must have at least one parameter. `allocate` then exercises global `operator new` lookup.

## `sources/llvm-project/clang/test/SemaCXX/PR16677.cpp`
Parser recovery regression from a malformed template parameter list (`template<class T, class Derived ...`). The goal is to get specific parse errors without crashing or cascading oddly.

## `sources/llvm-project/clang/test/SemaCXX/PR172001.cpp`
Reduced regression for builtin `<=>` requiring well-formed standard comparison category types. The five `TEST*` branches simulate malformed, missing, incomplete, templated, or wrong-typedef `std::partial_ordering`/`std::strong_ordering`; integration role is builtin spaceship result synthesis against library-provided types.

## `sources/llvm-project/clang/test/SemaCXX/PR19955.cpp`
Checks that addresses of `dllimport` variables/functions are not constant expressions, while still usable as template arguments. This is ABI-facing Windows behavior around import thunks and address identity.

## `sources/llvm-project/clang/test/SemaCXX/PR20110.cpp`
No-diagnostics regression for odd NTTP misuse patterns that Clang historically accepted: template parameter `char const *p` is dereferenced as if it were a pointer, and `int p` is returned as a pointer. The comments note these arguably should error in C++11.

## `sources/llvm-project/clang/test/SemaCXX/PR20334-std_initializer_list_diagnosis_assertion.cpp`
Guards the structural validation of `std::initializer_list`. The deliberately wrong definition should produce the layout-not-recognized diagnostic in C++11, and `f({1,2,3})` should be rejected outright in C++98.

## `sources/llvm-project/clang/test/SemaCXX/PR20705.cpp`
Two small template parsing/lookup regressions: invalid `decltype(int)` usage inside a local struct, and undeclared identifier `Invalid` in a dependent declaration. Purpose is clean diagnostics without crashes.

## `sources/llvm-project/clang/test/SemaCXX/PR21679.cpp`
Malformed top-level initializers intended to stack multiple parse errors on a final line without crashing. The study note is parser recovery and balanced-brace/bracket diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/PR22637.cpp`
No-diagnostics regression for anonymous union/struct members inside a class template and binding those fields to deleted/non-deleted overloads. `check(int&) = delete` vs `check(int const&)` ensures the anonymous members behave as lvalues/const-correctly inside `foo()`.

## `sources/llvm-project/clang/test/SemaCXX/PR23334.cpp`
Very small lambda capture regression ensuring a constexpr and const local captured in a lambda expression do not trigger stray diagnostics or SmallPtrSet corruption. The placement at file start is part of the reproducer.

## `sources/llvm-project/clang/test/SemaCXX/PR25848.cpp`
Warns that inline `g` is declared but not defined, despite a friend definition template inside `R<M>`. `m()` uses `g()`, so the file guards friend-injected function visibility and definition tracking.

## `sources/llvm-project/clang/test/SemaCXX/PR27037.cpp`
Checks cv-qualification enforcement for pointer-to-member function calls through a `const B`. Both `(b.*&B::f)()` and `((&b)->*&B::f)()` must diagnose dropping `const`.

## `sources/llvm-project/clang/test/SemaCXX/PR28101.cpp`
Parser/Sema robustness around illegal member declarations that look like constructors or template-ids in class scope (`T(A<T>)`, `T B<T>{}`, etc.). Each instantiation function ensures Clang survives template instantiation after the syntax errors.

## `sources/llvm-project/clang/test/SemaCXX/PR29152.cpp`
Regression ensuring unreachable-code analysis does not warn on `if (False && A())` even though `A` has a destructor and `operator bool()`. The focus is that the dead RHS should not trigger noise.

## `sources/llvm-project/clang/test/SemaCXX/PR31422.cpp`
Confirms Clang rejects conversion-function declarations that try to name a function type via `operator auto()(Ts&&...) const`. It is a parser/diagnostic corner for conversion operators.

## `sources/llvm-project/clang/test/SemaCXX/PR35832.cpp`
No-diagnostics test for accessing inherited anonymous union/struct members through qualified base paths in a diamond-ish hierarchy. `Z::a/b/c/d` prove nested anonymous members remain reachable.

## `sources/llvm-project/clang/test/SemaCXX/PR38235.cpp`
Checks that `constructor` attribute arguments must be integral constant expressions, not scoped-enum values. The later `switch` and forward-declared `enum class E2` keep the enum declarations otherwise valid.

## `sources/llvm-project/clang/test/SemaCXX/PR38913.cpp`
Codegen-facing test ensuring `abi_tag` attributes on nested class template members are instantiated onto emitted mangled names. `FileCheck` looks for `ATAG` and `BTAG` in `a()` and `b()` symbol names.

## `sources/llvm-project/clang/test/SemaCXX/PR40395.cpp`
No-diagnostics constant-evaluation/codegen regression involving `__uuidof(B)` as a template non-type argument. The key risk was infinite expansion of a template object in constexpr handling.

## `sources/llvm-project/clang/test/SemaCXX/PR41139.cpp`
No-diagnostics reduced case for constructor template argument deduction from a function pointer. `S1 s1(f1);` should not crash or mis-deduce.

## `sources/llvm-project/clang/test/SemaCXX/PR49534.cpp`
Simple error test: a `static union` with a virtual member function should emit both “does not declare anything” and “unions cannot have virtual functions”. Purpose is parser/semantic recovery.

## `sources/llvm-project/clang/test/SemaCXX/PR5086-ambig-resolution-enum.cpp`
No-diagnostics overload resolution case where an `enum` argument should disambiguate between `fun1(int, E)` and `fun1(unsigned, const char*)`. It guards ranking with enum exact matches.

## `sources/llvm-project/clang/test/SemaCXX/PR51712-large-array-constexpr-check-oom.cpp`
Resource-usage regression: a gigantic global array should not cause Clang to OOM during constexpr-related analysis under constrained `ulimit`. There is no semantic interest beyond memory behavior.

## `sources/llvm-project/clang/test/SemaCXX/PR57778.cpp`
Very small no-diagnostics test that `-fmodule-name` in C++20 mode on a non-module TU does not crash. `int a;` is just filler.

## `sources/llvm-project/clang/test/SemaCXX/PR62533.cpp`
Template diagnostic regression when `T::template fun_diff<V>` names an alias template but appears in a non-type-template position or `decltype`. The file ensures consistent substitution-failure and direct-error wording across function templates, statements, and class template instantiation.

## `sources/llvm-project/clang/test/SemaCXX/PR6562.cpp`
No-diagnostics regression for base-class constructor calls through nested classes in class templates. `A<T>::C` derives from `B` containing an `X x;`, so the test is about correct implicit ctor generation.

## `sources/llvm-project/clang/test/SemaCXX/PR6618.cpp`
Incomplete-type propagation test: `zed` contains forward-declared `bar`, `baz` contains `zed`, and `sizeof(baz)` forces the error path. It ensures the primary incomplete-field diagnostic is preserved.

## `sources/llvm-project/clang/test/SemaCXX/PR68542.cpp`
Consteval/constexpr diagnostic regression. `get_format<T>()` wrongly returns `nullptr` as `int`, `f(T)` then tries to return that `int` as `S`, and `constexpr S x = f(0);` forces both the conversion error and constexpr note.

## `sources/llvm-project/clang/test/SemaCXX/PR68605.cpp`
Shadow-warning consistency test for lambda init-captures of ordinary locals versus structured bindings under `-Wshadow` and `-Wshadow-all`. The key study point is policy: init-captures should only produce the stronger uncaptured-local warnings under `-Wshadow-all`, while true inner-body shadowing still warns normally.

## `sources/llvm-project/clang/test/SemaCXX/PR68885.cpp`
No-diagnostics partial-specialization regression for `decltype(auto)` NTTPs. `S<a>`, `S<(a)>`, and `S<((a))>` should all match the constrained partial specialization.

## `sources/llvm-project/clang/test/SemaCXX/PR7410.cpp`
Classic virtual override return-type mismatch test: `Derived::Foo()` returns `X` instead of `BaseReturn`. It pins the override diagnostic and note to the base declaration.

## `sources/llvm-project/clang/test/SemaCXX/PR75221.cpp`
Parser error test that a type alias template cannot define a struct inline (`using foo = struct foo { ... };`). `foo a;` merely forces follow-on parsing.

## `sources/llvm-project/clang/test/SemaCXX/PR76631.cpp`
Two diagnostics combined: exceptions are disabled so `throw int()` errors, and `[[clang::musttail]] return throw_int();` is invalid because `musttail` cannot decorate a call to a `[[noreturn]]` function. Purpose is semantic enforcement, not runtime behavior.

## `sources/llvm-project/clang/test/SemaCXX/PR7944.cpp`
Macro-expanded member-function reference regression. `MACRO(a.b->f());` should diagnose that `a.b` is a member function reference needing a call, despite going through the macro.

## `sources/llvm-project/clang/test/SemaCXX/PR8012.cpp`
Tiny parser test rejecting `operator+` as a parameter name. This is straightforward token classification coverage.

## `sources/llvm-project/clang/test/SemaCXX/PR8385.cpp`
Crash-only malformed-template file. It intentionally leaves the syntax unconstrained and just verifies Clang exits with errors instead of crashing.

## `sources/llvm-project/clang/test/SemaCXX/PR86790.cpp`
Regression for `using enum` on unscoped unnamed enums inside normal scope and nested structs. The first case used to crash; later `static_assert`s verify injected enumerators in nested contexts, while `t.D` in `N2` remains invalid because the `using enum` lives in the inner anonymous struct only.

## `sources/llvm-project/clang/test/SemaCXX/PR8755.cpp`
Dependent type-specifier diagnostic regression: `class A<T>::iterator foo;` should complain that typedef `iterator` cannot be referenced with the `class` elaborated specifier. `f<int>()` instantiates the case.

## `sources/llvm-project/clang/test/SemaCXX/PR8884.cpp`
No-diagnostics test for class and friend declarations inside `extern "C"` linkage blocks. The interesting point is that C linkage does not prevent member access syntax or friendship here.

## `sources/llvm-project/clang/test/SemaCXX/PR9459.cpp`
Malformed template-heavy syntax reducer whose purpose is not to crash. Diagnostics are intentionally loose and numerous; the file stresses parser recovery.

## `sources/llvm-project/clang/test/SemaCXX/PR9460.cpp`
Another reduced parser-crash file combining templates, stray identifiers, and malformed nested structs inside constructor parameter lists. It mainly exercises error recovery.

## `sources/llvm-project/clang/test/SemaCXX/PR9461.cpp`
Further parser recovery stress: forward declarations, malformed member declarations, constructor definitions, and an unterminated derived-class definition. Purpose is stable diagnostics without assertions.

## `sources/llvm-project/clang/test/SemaCXX/PR9572.cpp`
Tests the consequences of inheriting from a base with private destructor: in C++98 this is an accessibility error, while in later modes it yields implicitly deleted destructors and override issues. `Foo`, `Bar`, and `Baz` exercise object construction, derived destruction, and member containment.

## `sources/llvm-project/clang/test/SemaCXX/PR97308.cpp`
Codegen crash regression around aggregate initialization of a nested struct containing an enum, `int`, non-trivial `c`, and default member initializer. `B::e k{B::e::f, int(), b};` is the reproducer.

## `sources/llvm-project/clang/test/SemaCXX/PR98671.cpp`
Two overload-resolution regressions: taking the address of overloaded conversion functions (`&S1::operator int`) should fail cleanly, and two constrained templated constructors in `S2<int>` should be ambiguous. This is modern overload-set handling coverage.

## `sources/llvm-project/clang/test/SemaCXX/PR9884.cpp`
No-diagnostics constructor-base-initializer access test. `Derived::Derived(int)` should be able to call protected `Base(int)`.

## `sources/llvm-project/clang/test/SemaCXX/PR9902.cpp`
No-diagnostics test for allocator-traits style `rebind_alloc` when the allocator itself is a variadic class template. It validates alias-template expansion through `__allocator_traits_rebind`.

## `sources/llvm-project/clang/test/SemaCXX/PR9908.cpp`
Companion allocator-traits regression for allocators exposing a nested `rebind<U>::other`. `rebind_traits<double>` is the final integration point.

## `sources/llvm-project/clang/test/SemaCXX/_Alignas.cpp`
Checks `_Alignas` parsing in C++ as an extension and normal C behavior. It covers declaration ordering, use on types in casts (ignored), struct members, and invalid use on function parameters; risk is parser ambiguity and consistency of ignored-attribute diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/__null.cpp`
Validates GNU `__null` semantics in C++: pointer assignment, integer assignment, size matching `void*`, and compile-time zero-ness. The conditional operator with `A()` confirms `__null` only integrates with pointer-like operand sets.

## `sources/llvm-project/clang/test/SemaCXX/__try.cpp`
Borland/Windows extension test for `__except`, `__finally`, and `__leave` in C++ with exceptions enabled. The main function demonstrates nested SEH and C++ exceptions, while `PR17584` and `test___leave` cover templates and misuse diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/aarch64-streaming-sve-vector-conversions.cpp`
AArch64 SVE/SME test for fixed-size GNU vectors versus scalable SVE types in normal, locally streaming, and streaming-compatible contexts. The typedef pairs and the three functions encode that conversions depend on matching streaming vector size domains; this is ABI-sensitive because streaming mode changes vector bitwidth assumptions.

## `sources/llvm-project/clang/test/SemaCXX/aarch64-sve-explicit-casts-fixed-size.cpp`
Positive test that explicit casts between fixed-size SVE vector-length-specific typedefs and scalable SVE vector types are accepted regardless of element type/width. The `CAST`/`TESTCASE` macros systematically cover float, int, and bool forms.

## `sources/llvm-project/clang/test/SemaCXX/aarch64-sve-lax-vector-conversions.cpp`
Checks how `-flax-vector-conversions={none,integer,all}` affects implicit conversions between fixed-size GNU/SVE vectors and scalable SVE types. The functions separate integer-only permissive cases from full floating cases; study note: `svbool_t` remains special and intentionally incompatible across these modes.

## `sources/llvm-project/clang/test/SemaCXX/aarch64-sve-resolve-type.cpp`
No-diagnostics reduced case for dependent type resolution involving an SVE builtin type `__SVFloat32_t`, `decltype`, alias templates, and lambdas. It mainly protects template substitution and overload resolution in the presence of target-specific builtin vector types.

## `sources/llvm-project/clang/test/SemaCXX/aarch64-sve-vector-conditional-op.cpp`
Negative test for vector conditional operator rules with SVE types. It ensures the condition vector must have the same lane count as the result type and both branch operands must be the same type.

## `sources/llvm-project/clang/test/SemaCXX/abstract.cpp`
Extensive semantic suite for abstract classes: `__is_abstract`, object/array/parameter/return prohibitions, implicit overriding of pure virtual destructor/assignment, template instantiation cases, virtual-base init warnings, static inline members, friend definitions, and deleted/member access interactions. This is a core Sema policy file, so risks center on diagnostic wording and the cost of abstractness checks in dependent contexts.

## `sources/llvm-project/clang/test/SemaCXX/access-base-class.cpp`
Tests access control on base-class conversions, including private inheritance, implicit private class inheritance, virtual inheritance ambiguities, and template-instantiation note quality. The `T1`-`T8` namespaces progressively cover direct conversions and dependent access-triggering scenarios.

## `sources/llvm-project/clang/test/SemaCXX/access-control-check.cpp`
Focuses on general access checking, including inherited private members and access checks during substitution into default arguments. `GH83608` and `GH62444` are the interesting modern cases where constructor accessibility must be checked in the right context.

## `sources/llvm-project/clang/test/SemaCXX/access-member-pointer.cpp`
Regression for access control when casting a member function pointer through a private base. `B::foo()` can form the cast internally; `bar()` cannot.

## `sources/llvm-project/clang/test/SemaCXX/access.cpp`
Large access-control suite covering redeclarations with different access, friend aliases/templates, access through alias template instantiation, access in local `extern` array bounds, lambda/friend interactions, overloaded member function pointer selection, and template lookup. It is a broad front-end policy file for access checking in dependent and non-dependent contexts.

## `sources/llvm-project/clang/test/SemaCXX/accessible-base.cpp`
Covers ambiguous direct-base accessibility diagnostics and Microsoft compatibility mode behavior. `Y2`, `Z1`, and `Z2` intentionally create duplicate `A` subobjects; standard mode errors on conversion, while MS mode warns as an extension.

## `sources/llvm-project/clang/test/SemaCXX/addr-label-in-coroutines.cpp`
Negative coroutine test prohibiting GNU address-of-label in coroutine bodies, including within nested coroutine lambdas. The dependency on `Inputs/std-coroutine.h` provides the coroutine scaffolding; risk is special-case Sema rejecting an extension only when coroutine lowering applies.

## `sources/llvm-project/clang/test/SemaCXX/addr-of-overloaded-function-casting.cpp`
Detailed matrix for casting overloaded functions/templates to function, function-pointer, and function-reference types with C-style, `static_cast`, and `reinterpret_cast`. It pins both overload resolution and high-quality mismatch diagnostics for parameters, return types, and member qualifiers.

## `sources/llvm-project/clang/test/SemaCXX/addr-of-overloaded-function.cpp`
Companion overloaded-function address test covering implicit selection, ambiguous overload sets, member/static overloads, template functions, quality of mismatch notes, and cv-qualified member function pointers. It also includes the “did you mean to call it?” diagnostic when an overloaded member function name appears in expression context.

## `sources/llvm-project/clang/test/SemaCXX/address-of-temporary.cpp`
Warns on taking the address of temporary objects directly and through array-to-pointer decay. The `PointerToArrayDecay` namespace is the key study area: Clang tracks when a pointer into a temporary array/object will dangle at the end of the full-expression.

## `sources/llvm-project/clang/test/SemaCXX/address-of.cpp`
General address-taking diagnostics: invalid use of instance members in static methods, addressing enumerators and NTTPs, extra `&` on overloaded function names, and a template case ensuring no false error when taking the address of a dependent pure virtual definition. Integration role is core expression Sema.

## `sources/llvm-project/clang/test/SemaCXX/address-packed-member-memops.cpp`
No-diagnostics regression that memops on a packed subobject’s address are allowed. The packed `A::b` field is intentionally passed to `memcpy`, `memmove`, `memset`, and `memcmp`; this protects Clang from over-eager packed-member address warnings in library-call contexts.
