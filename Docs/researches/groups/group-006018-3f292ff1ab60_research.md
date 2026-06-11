## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_tile_for.cpp`
Purpose: OpenMP codegen regression for `#pragma omp for` + `tile sizes(4)` + `unroll partial`. Important symbols are `func`, placeholder `body(...)`, the `RUN:` pipelines, and `FileCheck` IR patterns validating captured bounds math, `__kmpc_for_static_init_4u` scheduling, tiled/unrolled induction vars, and loop metadata `llvm.loop.unroll.count = 2`. Dependencies/integration: Clang OpenMP lowering, LLVM IR emission, PCH round-trip stability, and libomp runtime entrypoints. Risk/study note: this is tightly coupled to exact IR shape and unsigned trip-count arithmetic, so small lowering refactors can break the test even if semantics stay correct.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_unroll_for.cpp`
Purpose: verifies nested lowering for two consecutive `#pragma omp unroll partial` directives on an OpenMP `for`. Important symbols are the synthetic IV temporaries (`DOTUNROLLED_IV__UNROLLED_IV_I*`, `DOTUNROLL_INNER_IV*`) and metadata checks showing both inner and outer generated loops carry unroll count `2`. Dependencies/integration: OpenMP canonical loop formation, runtime static scheduling calls, and AST/PCH serialization preserving directive stacks. Risk/study note: the test depends on exact nesting depth and naming-independent control-flow structure, so it guards against accidental collapse of the double-unroll transform.

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_unroll_for_attr.cpp`
Purpose: same semantic/codegen coverage as the prior test, but via the C++ attribute spelling `[[omp::sequence(directive(for), directive(unroll partial), directive(unroll partial))]]`. Important symbols are `func`, `body`, and the identical IR/metadata expectations proving attribute-based directive sequencing maps to the pragma path. Dependencies/integration: OpenMP attribute parsing, semantic lowering to directive stacks, LLVM IR emission, and PCH round-trip. Risk/study note: this is mainly parity coverage; if pragma and attribute paths diverge, this catches it.

## `sources/llvm-project/clang/test/OpenMP/unroll_messages.cpp`
Purpose: semantic diagnostics test for invalid OpenMP `unroll` usage. Important coverage includes non-loop statements after `#pragma omp unroll`, malformed `partial(...)` clause syntax, non-ICE and non-positive factors, repeated/mutually-exclusive `full` vs `partial` clauses, non-constant full-unroll trip counts, nesting with `for`/`tile`, template instantiation diagnostics, and the GH139267 crash regression. Dependencies/integration: OpenMP parser/sema, template instantiation diagnostics, and recovery behavior under `-verify`. Risk/study note: many checks are precise wording/location tests, so diagnostic text churn can cause noise.

## `sources/llvm-project/clang/test/OpenMP/varargs.cpp`
Purpose: validates that `__builtin_va_start` is rejected inside an OpenMP captured statement. Important symbols are `f(int a, ...)`, `#pragma omp parallel for`, and the expected error on `__builtin_va_start(ap, a)`. Dependencies/integration: captured-region semantic restrictions for both `-fopenmp` and `-fopenmp-simd`; the `SIMD-ONLY0-NOT` check ensures no runtime/offload calls appear for simd-only mode. Risk/study note: tiny test but ABI-relevant because varargs handling inside outlined regions is unsafe.

## `sources/llvm-project/clang/test/OpenMP/vla_crash.c`
Purpose: codegen regression for VLAs captured into OpenMP serialized parallel regions, plus warning preservation for incompatible pointer types. Important symbols are globals `a`, functions `foo`/`bar`, VLA-shaped pointers `int (*b)[a]`, `int *(**c)[a]`, and the checked outlined functions `foo.omp_outlined` / `bar.omp_outlined` with VLA extents passed as `i64` parameters. Dependencies/integration: OpenMP outlining, VLA type capture, pointer arithmetic/codegen, and serialized parallel runtime calls. Risk/study note: VLA lowering is brittle because runtime shape arguments and pointee types must stay aligned across host and outlined functions.

## `sources/llvm-project/clang/test/OpenMP/vla_iterator_cache_bug.c`
Purpose: regression for a cache/reuse bug in task `depend(iterator(...))` lowering with VLA-sized dependence arrays. Important symbols are `bounds1`, `bounds2`, `fun1`, and the `CHECK` / `CHECK-NOT` pair ensuring the second task does not incorrectly reuse the first VLA allocation size symbol. Dependencies/integration: OpenMP task dependence lowering and VLA allocation in generated IR. Risk/study note: the failure mode is stale iterator-cache state between separate task constructs.

## `sources/llvm-project/clang/test/OpenMP/x86_target_exceptions.cpp`
Purpose: analyzer-only regression showing a `try`/`catch` inside `#pragma omp declare target` on x86 target-device mode should not warn/crash. Important symbols are `foo`, local `error`, and `-Wopenmp-target-exception -analyze` under `-fopenmp-is-target-device`. Dependencies/integration: static analyzer plus target-device semantic path for C++ exceptions. Risk/study note: this is not codegen coverage; it mostly protects diagnostic policy and analyzer stability.

## `sources/llvm-project/clang/test/OpenMP/x86_target_throw.cpp`
Purpose: companion analyzer regression for a plain `throw` inside `declare target`. Important symbol is `foo()` throwing `404`, with `expected-no-diagnostics`. Dependencies/integration: OpenMP target-device semantic path plus analyzer exception handling. Risk/study note: confirms the warning flag currently does not flag this pattern for x86 registered target tests.

## `sources/llvm-project/clang/test/OpenMP/x86_target_try_catch.cpp`
Purpose: analyzer regression for a `try` block in `declare target` that does not actually throw. Important symbol is `foo` returning `error`, using `try`/`catch` to exercise control-flow modeling. Dependencies/integration: target-device parsing/analyzer handling of exception syntax. Risk/study note: serves as a no-warning baseline next to the throw/catch variants.

## `sources/llvm-project/clang/test/PCH/Inputs/__va_list_tag-typedef.h`
Purpose: minimal PCH input header defining `va_list_1` as an alias of libc `va_list`. Important symbols are `#include <stdarg.h>` and `typedef va_list va_list_1;`. Dependencies/integration: used by PCH tests checking `va_list`-related builtin type serialization. Risk/study note: tiny header, but `va_list` is target/libc-sensitive so aliasing bugs often surface only through serialization.

## `sources/llvm-project/clang/test/PCH/Inputs/__va_list_tag.h`
Purpose: alternate `va_list` fixture that bypasses libc by defining `typedef __builtin_va_list va_list;`. Important symbols are that typedef and `extern int myvfprintf(const char *, va_list);`. Dependencies/integration: used by a FreeBSD-target PCH regression for `__builtin_va_list` identity. Risk/study note: ABI-sensitive because builtin `va_list` representation is target dependent.

## `sources/llvm-project/clang/test/PCH/Inputs/arc.h`
Purpose: Objective-C ARC PCH fixture for CoreFoundation bridging. Important symbols are CF typedefs, ARC-sensitive `BRIDGE` macro using `__has_feature(objc_arc)`, and `array0`/`array1` typedefs that force bridge casts in unevaluated `sizeof`. Dependencies/integration: ARC semantic analysis, ObjC type bridging, and PCH persistence of feature-driven macros/types. Risk/study note: especially useful because bridge casts in unevaluated contexts historically serialize poorly.

## `sources/llvm-project/clang/test/PCH/Inputs/bounds-safety-attributed-type.h`
Purpose: fixture for counted-by attribute round-trip. Important symbol is `struct Test` with `int fam[] __attribute__((counted_by(count)));`. Dependencies/integration: bounds-safety attribute parsing, AST printing/dumping, and PCH deserialization. Risk/study note: attribute references another field, so correct cross-field linkage must survive serialization.

## `sources/llvm-project/clang/test/PCH/Inputs/case-insensitive-include.h`
Purpose: simple include target for case-insensitive filesystem PCH validation. Important symbol is `struct S { int x; };` behind `#pragma once`. Dependencies/integration: header identity/inode tracking across differently cased include spellings. Risk/study note: behavior is filesystem-dependent, hence the explicit test requirement.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-decls1.h`
Purpose: first half of a chained-PCH declaration merge test. Important symbols are declarations for `f`, `two`, overloaded/redeclared `many`, forward `struct many`, and plain `noret`. Dependencies/integration: chained AST merging across later headers. Risk/study note: intentionally leaves some declarations incomplete so the second header can refine them.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-decls2.h`
Purpose: second half of the declaration merge fixture. Important symbols are `g`, `struct two`, `one`, `struct three`, another pair of `many` declarations ending with a definition, and `noret` gaining `__attribute__((noreturn))`. Dependencies/integration: validates attribute and completeness updates in chained PCHs. Risk/study note: `noreturn` refinement is a good check that redeclaration merging preserves function properties.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-ext_vector1.h`
Purpose: first chained-PCH fixture for ext-vector types. Important symbol is `typedef __attribute__((ext_vector_type(2))) float float2;`. Dependencies/integration: vector type serialization and later use in swizzle diagnostics. Risk/study note: vector extents participate in type identity, so mismatches are visible quickly.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-ext_vector2.h`
Purpose: second chained-PCH vector fixture. Important symbol is `typedef __attribute__((ext_vector_type(4))) float float4;`. Dependencies/integration: complements `float2` to test swizzle result typing across chained PCH inputs. Risk/study note: small but ABI/tooling relevant because ext-vector layout is target-sensitive.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-external-defs1.h`
Purpose: first external-definition fixture for chained PCH emission tests. Important symbols are tentative globals `x`, `x2`, incomplete arrays, `static int z`, and `struct S s;`. Dependencies/integration: AST file tracking of tentative definitions vs internal linkage vs incomplete objects. Risk/study note: static `z` should stay absent from final IR, which is the main negative check.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-external-defs2.h`
Purpose: second external-definition fixture layered on the first. Important symbols are tentative `y`, `y2`, another `static z`, and incomplete arrays including `incomplete_array3`. Dependencies/integration: chained-PCH external definition coalescing. Risk/study note: duplicates and incompletes are deliberate to catch double-emission bugs.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-macro-override1.h`
Purpose: first macro-state fixture for chained PCH override tests. Important symbols are unavailable `f`, `g` macro-redirection, object-like macro `x`, `h2`, and define/undef of `h3`. Dependencies/integration: preprocessing record serialization and later macro override/undef merging. Risk/study note: tests both function-like and object-like macro replacement.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-macro-override2.h`
Purpose: second macro override layer. Important symbols are `#define f() g()`, `#undef g/h/h2`, redefining `h`, object `int x`, and real function `int h3(void);`. Dependencies/integration: chained macro lifetime updates across AST files. Risk/study note: final source behavior depends on precise macro shadowing order.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-macro1.h`
Purpose: tiny macro fixture defining `FOOBAR` to expand to `void f(void);`. Dependencies/integration: chained-PCH macro reconstitution and AST printing. Risk/study note: trivial by design; failures indicate macro table deserialization issues, not semantic complexity.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-macro2.h`
Purpose: companion fixture defining `BARFOO` as `void g(void);`. Dependencies/integration: same macro-chain coverage as above, but in a second AST layer. Risk/study note: paired with `chain-macro.c` to confirm both macros survive chaining.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-remap-types1.h`
Purpose: ObjC/C++-style type remapping fixture across chained PCH files. Important symbols are forward `@class X`, `struct Y { X *my_X; }`, and interface `X` with property `prop`. Dependencies/integration: Objective-C interface/type remapping when later headers add uses or categories. Risk/study note: forward-declared ObjC classes inside C structs are good serialization stressors.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-remap-types2.h`
Purpose: second remap-types layer adding uses of `X`. Important symbols are `void h(X*)`, category `X (Blah)`, and `void g(X*)`. Dependencies/integration: ensures prior class/interface identity is reused rather than duplicated. Risk/study note: category deserialization historically exposes remapping bugs.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-selectors1.h`
Purpose: first Objective-C selector fixture. Important symbols are interface `X`, methods `f`, `f2`, `g:`, `h:foo:`, helper `foo1()` using `@selector(f)`, and category `X (Blah)`. Dependencies/integration: selector tables and category merging through PCH. Risk/study note: commented FIXME notes show warning verification in headers is intentionally avoided.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-selectors2.h`
Purpose: second selector fixture adding unrelated `Y` methods and another category on `X`. Important symbols are `Y` methods `f/f2/x/y/e`, helper `foo2`, and `X (Blarg)`. Dependencies/integration: selector uniquing plus category merging. Risk/study note: selector pools are global-ish compiler structures, so chained AST replay matters.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-trivial1.h`
Purpose: empty first chained-PCH input used only to ensure empty AST layers are accepted. Dependencies/integration: AST container plumbing. Risk/study note: any failure here would indicate infrastructure assumptions about non-empty inputs.

## `sources/llvm-project/clang/test/PCH/Inputs/chain-trivial2.h`
Purpose: empty second chained-PCH input. Dependencies/integration: same trivial chain coverage. Risk/study note: pairs with the first file to ensure no-op chaining is safe.

## `sources/llvm-project/clang/test/PCH/Inputs/cuda.h`
Purpose: minimal CUDA surface header for testing PCH with CUDA syntax. Important symbols are CUDA attribute macros, `dim3`, `cudaStream_t`, and `cudaConfigureCall`. Dependencies/integration: CUDA host/device attributes, default arguments, and AST serialization without requiring full CUDA headers. Risk/study note: deliberately skeletal; only enough declarations to exercise parser/sema paths.

## `sources/llvm-project/clang/test/PCH/Inputs/cxx-method.h`
Purpose: C++ method declaration fixture. Important symbols are `struct S` with normal method `m`, constructors, and conversion operators to `char*` / `const char*`. Dependencies/integration: member/function declaration deserialization and later out-of-line definitions. Risk/study note: overloaded conversion operators are useful mangling and overload-set checks.

## `sources/llvm-project/clang/test/PCH/Inputs/cxx11-statement-attributes.h`
Purpose: header-only template used to verify statement attribute serialization. Important symbol is `template<const int N> int f(int n)` containing `[[clang::fallthrough]]` plus an intentionally missing fallthrough annotation on the next case. Dependencies/integration: statement attributes in templates, warning emission on instantiation, and PCH round-trip. Risk/study note: warning source locations must continue to point into the header.

## `sources/llvm-project/clang/test/PCH/Inputs/fixed-point-literal.h`
Purpose: fixed-point literal fixture. Important symbols are `sf`, `f`, and `la` with `_Fract` / `_Accum` literal suffixes. Dependencies/integration: target-independent AST storage/printing of fixed-point literals via PCH. Risk/study note: literal semantics are easy to lose if only token text, not semantic value, is serialized.

## `sources/llvm-project/clang/test/PCH/Inputs/gch-probe.h`
Purpose: minimal header used to test GCC-style `.gch` probing behavior. Important symbol is `void g(void);`. Dependencies/integration: frontend header search / PCH probing rather than AST content. Risk/study note: content is irrelevant; file existence and format detection are what matter.

## `sources/llvm-project/clang/test/PCH/Inputs/glob-delete-with-virtual-dtor.h`
Purpose: fixture for MS ABI deleting-destructor codegen through PCH. Important symbols are classes `H` and `S`, each with private class `operator delete`, virtual destructors, and `in_pch_tests()` performing `::delete h`. Dependencies/integration: virtual deleting destructor emission, global-vs-class delete selection, and PCH codegen. Risk/study note: ABI-sensitive; global delete syntax must bypass class delete even with virtual dtors.

## `sources/llvm-project/clang/test/PCH/Inputs/ignored-pch.h`
Purpose: tiny header for `-ignore-pch` option tests. Important symbol is inline `f()` returning `42`, guarded by include guards. Dependencies/integration: command-line option handling for creating/using PCHs. Risk/study note: when `-ignore-pch` is active, this header should be treated like ordinary source or skipped entirely depending on action.

## `sources/llvm-project/clang/test/PCH/Inputs/libroot/usr/include/reloc.h`
Purpose: relocatable-PCH/system-header path fixture. Important symbols are include of `<reloc2.h>` and global `int x = 2;`, with comment that line numbers matter. Dependencies/integration: header path rebasing and diagnostic/source-location fidelity. Risk/study note: exact line placement is part of the test contract.

## `sources/llvm-project/clang/test/PCH/Inputs/libroot/usr/include/reloc2.h`
Purpose: companion relocatable-header fixture. Important symbols are `<stddef.h>` include and `int y = 2;`, again with line-number-sensitive spacing. Dependencies/integration: source location remapping in PCH. Risk/study note: spacing/comments are semantically part of the test.

## `sources/llvm-project/clang/test/PCH/Inputs/modulemaps-nomodules/header.h`
Purpose: intentionally empty header used in module-map/PCH interactions. Dependencies/integration: likely tests header presence without module semantics. Risk/study note: emptiness is deliberate.

## `sources/llvm-project/clang/test/PCH/Inputs/modules/Foo.h`
Purpose: simple module/PCH input exposing one function and typedef. Important symbols are `make_foo()` and `typedef int MyType;`. Dependencies/integration: imported declarations in PCH/module hybrid tests. Risk/study note: no local complexity; mainly a stable named entity source.

## `sources/llvm-project/clang/test/PCH/Inputs/msvc-vector-deleting-dtors.h`
Purpose: MSVC ABI fixture for vector deleting destructor behavior. Important symbols are `Base1::operator delete[]`, `Base2::operator delete`, `Derived` with virtual dtor, and `in_h_tests` calling both global and unqualified `delete[]`. Dependencies/integration: delete expression lowering under MS ABI. Risk/study note: unqualified `delete[] p1` should consider class-specific delete[], unlike `::delete[] p`.

## `sources/llvm-project/clang/test/PCH/Inputs/namespaces.h`
Purpose: namespace serialization fixture. Important symbols are reopened `N1`, nested `N2::Inner`, anonymous namespaces, namespace alias `Alias1`, `using namespace N2::Inner`, `extern "C"` block, and inline namespace `N4`. Dependencies/integration: namespace merging, lookup, aliases, using-directives, and anonymous namespace identity through PCH. Risk/study note: many namespace forms in one file make it a good AST round-trip sampler.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-hdrstop-use.cpp`
Purpose: consumer for `#pragma hdrstop` PCH-through-header-stop tests. Important symbols are includes of `pch-through1.h` / `pch-through2.h`, local `bar()`, declaration `int pch();`, and `main()` combining all contributions. Dependencies/integration: split-PCH boundary handling around `#pragma hdrstop`. Risk/study note: AST dump checks ensure entities after the hdrstop boundary are not accidentally captured.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-no-hdrstop-use.cpp`
Purpose: simpler hdrstop consumer without AST dump assertions. Important symbols are same includes, `bar`, `pch`, and `main()`. Dependencies/integration: verifies runtime-use correctness when PCH is built through hdrstop. Risk/study note: useful baseline against the more inspection-heavy sibling.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through-macro.h`
Purpose: macro-only hdrstop-through fixture. Important symbols are `Source(x,y)` and `InOut(size)` layered macro definitions. Dependencies/integration: macro state crossing the hdrstop boundary. Risk/study note: no semantic code; failures indicate preprocessing-state issues.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through-use0.cpp`
Purpose: trivial TU used in pch-through tests. Important symbol is empty `foo()`. Dependencies/integration: likely baseline/no-include case. Risk/study note: intentionally minimal.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through-use1.cpp`
Purpose: hdrstop consumer that includes `pch-through1.h` and `pch-through3.h`, then calls `through2(0)` without directly including its declaration here. Dependencies/integration: validates chained inclusion visibility through the PCH pipeline. Risk/study note: implicit reliance on PCH-imported declarations is the point.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through-use2.cpp`
Purpose: second hdrstop consumer calling `through4(0)` with no visible include in the file. Dependencies/integration: tests declaration reachability through precompiled state. Risk/study note: good for catching missing transitive PCH imports.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through-use3a.cpp`
Purpose: macro-state fixture that defines `AFOO` then includes `pch-through1.h`. Dependencies/integration: tests PCH invalidation or alternate paths driven by pre-include macro definitions. Risk/study note: only macro environment matters.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through-use3b.cpp`
Purpose: variant macro-state fixture defining `AFOO` and `BFOO` before including `pch-through1.h`. Dependencies/integration: same as above, but with a different macro set. Risk/study note: used to validate macro-sensitive PCH reuse.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through-use3c.cpp`
Purpose: final consumer checking macro `A` is available. Important symbol is `int a = A;`. Dependencies/integration: macro propagation through the pch-through setup. Risk/study note: `expected-no-diagnostics` means macro state must match exactly.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through1.h`
Purpose: simple through-header fixture defining `THROUGH1` and declaring `through1(int)`. Dependencies/integration: used in hdrstop/PCH path tests. Risk/study note: mostly presence/ordering sensitive.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through2.h`
Purpose: analogous fixture for `THROUGH2` and `through2(int)`. Dependencies/integration: hdrstop and transitive-include coverage. Risk/study note: trivial.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through3.h`
Purpose: analogous fixture for `THROUGH3` and `through3(int)`. Dependencies/integration: same. Risk/study note: trivial.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through3c.h`
Purpose: macro-only fixture defining `A 1`. Dependencies/integration: macro visibility across PCH through-headers. Risk/study note: used by `pch-through-use3c.cpp`.

## `sources/llvm-project/clang/test/PCH/Inputs/pch-through4.h`
Purpose: analogous fixture for `THROUGH4` and `through4(int)`. Dependencies/integration: pch-through visibility tests. Risk/study note: trivial.

## `sources/llvm-project/clang/test/PCH/Inputs/pr27445.h`
Purpose: small virtual-dtor fixture for a PCH regression. Important symbol is `struct Info` with virtual dtor and method `hash()`. Dependencies/integration: likely ABI and key-function-related serialization. Risk/study note: virtual members force richer class metadata than a plain POD.

## `sources/llvm-project/clang/test/PCH/Inputs/pragma-diag-push.h`
Purpose: minimal fixture containing only `#pragma clang diagnostic push`. Dependencies/integration: diagnostic state persistence through PCH. Risk/study note: no matching `pop` here, so tests usually care about stack state serialization.

## `sources/llvm-project/clang/test/PCH/Inputs/pragma-once.h`
Purpose: `#pragma once` fixture with a real definition `int x = 3;`. Dependencies/integration: include-once semantics and state persistence under PCH. Risk/study note: uses a definition, so double-inclusion bugs manifest clearly.

## `sources/llvm-project/clang/test/PCH/Inputs/pragma-once2-pch.h`
Purpose: wrapper header including `pragma-once2.h`, used to build PCHs. Dependencies/integration: tests PCH created from a wrapper around a once-only header. Risk/study note: used in timestamp and stream-type tests.

## `sources/llvm-project/clang/test/PCH/Inputs/pragma-once2.h`
Purpose: once-only inline function fixture. Important symbol is `inline void f() {}`. Dependencies/integration: PCH invalidation/timestamp tests and include stream analysis. Risk/study note: simple enough that only header identity matters.

## `sources/llvm-project/clang/test/PCH/Inputs/preamble.h`
Purpose: minimal declaration `int f(int);` for preamble/PCH tests. Dependencies/integration: preamble reuse rather than AST complexity. Risk/study note: no hidden behavior.

## `sources/llvm-project/clang/test/PCH/Inputs/std-compare.h`
Purpose: hand-rolled `<compare>` subset used to exercise C++20 three-way comparison through PCH. Important symbols are `partial_ordering`, `weak_ordering`, `strong_ordering`, helper enums, `_CmpUnspecifiedParam`, numerous friend comparison operators, and `<=>` overloads. Dependencies/integration: constexpr evaluation, overloaded operators, inline variables, and comparison-category conversions. Risk/study note: large semantic surface in a local header avoids depending on libc++, but it means the test assumes this simplified model exactly.

## `sources/llvm-project/clang/test/PCH/Inputs/type_aware_destroying_new_delete.h`
Purpose: fixture for type-aware allocation/deallocation and destroying delete serialization. Important symbols are `std::destroying_delete_t`, `std::type_identity`, classes `A`..`E` with various member/global `operator new/delete` signatures, and `in_pch_tests()` performing `new`/`delete` for each. Dependencies/integration: overload resolution for allocation functions, destroying delete, align_val_t, and PCH AST persistence. Risk/study note: this is ABI-significant because the selected allocation/deallocation signature changes codegen.

## `sources/llvm-project/clang/test/PCH/Inputs/typo.h`
Purpose: tiny Objective-C fixture for typo-correction tests. Important symbol is `@interface NSString +alloc`. Dependencies/integration: name lookup and typo suggestions in ObjC contexts. Risk/study note: minimal on purpose.

## `sources/llvm-project/clang/test/PCH/Inputs/typo.hpp`
Purpose: C++ typo-correction fixture with nested namespaces/templates. Important symbols are `boost::function` and `boost::graph::adjacency_list`. Dependencies/integration: typo-correction across namespace hierarchies in serialized ASTs. Risk/study note: common library-like names make suggestions easy to validate.

## `sources/llvm-project/clang/test/PCH/Inputs/va_arg.h`
Purpose: Windows/MS-style varargs helper header. Important symbols are `__ms_va_list`, `__ms_va_start`, and `__ms_va_end` macros over builtin intrinsics. Dependencies/integration: builtin vararg type/function serialization. Risk/study note: ABI-sensitive because MS and SysV varargs differ.

## `sources/llvm-project/clang/test/PCH/Inputs/working-directory-1.h`
Purpose: simple template fixture for working-directory/source-location tests. Important symbol is template `A<T>` with a constructor containing local variable `a`. Dependencies/integration: source file path handling in ASTs. Risk/study note: local statement positions may matter more than semantics.

## `sources/llvm-project/clang/test/PCH/__va_list_tag-typedef.c`
Purpose: regression for a prior crash/compile error around `va_list` typedefs imported from PCH in both C and C++. Important symbols are local `typedef __builtin_va_list va_list_2` and `test(...){ va_list args; va_start(args, format); }`. Dependencies/integration: PCH import of system `va_list`, builtin macro/function handling, and language-mode differences. Risk/study note: duplicate-but-distinct `va_list` aliases must not confuse the compiler.

## `sources/llvm-project/clang/test/PCH/__va_list_tag.c`
Purpose: FreeBSD-target regression for `__builtin_va_list` through PCH. Important symbol is `myvprintf` forwarding to `myvfprintf(fmt, args)`. Dependencies/integration: target-specific builtin `va_list` representation and PCH reuse. Risk/study note: target requirement suggests earlier failures were ABI/layout specific.

## `sources/llvm-project/clang/test/PCH/aarch64-sve-types.c`
Purpose: ensures AArch64 SVE builtin vector/predicate types survive PCH serialization, including HIP aux-triple creation. Important symbols are globals of `__SVInt*`, `__SVUint*`, `__SVFloat*`, `__SVBfloat16_t`, and `__SVBool_t`. Dependencies/integration: target-specific builtin types, PCH reading across multiple frontends/aux targets. Risk/study note: these types are opaque and target-defined, so AST deserialization must preserve exact identities.

## `sources/llvm-project/clang/test/PCH/aix-pragma-pack.c`
Purpose: extensive AIX/XL `#pragma pack` / `#pragma align(natural)` round-trip test. Important configuration is the `HEADER` split plus mode macros `SET`, `RESET`, `PUSH`, `PUSH_POP`, `ALIGN_NATURAL`; checks verify warning text from `#pragma pack(show)` and record layout for `struct D`. Dependencies/integration: target-specific pragma state serialization, pack stack behavior, and AST/PCH consistency on 32- and 64-bit AIX. Risk/study note: pragma state is global compiler state, so update records must restore it exactly.

## `sources/llvm-project/clang/test/PCH/asm-label.cpp`
Purpose: regression for PCH round-trip of `asm goto` with labels inside a function template. Important symbols are `MyMethod`, label `some_path`, and `asm goto` operands referring to that label; `test()` instantiates it after PCH import. Dependencies/integration: GNU inline asm, labels-as-values/goto semantics, and template body serialization. Risk/study note: label references inside inline asm are easy to break because they bind to statement-local AST nodes.

## `sources/llvm-project/clang/test/PCH/asm.c`
Purpose: consumer for `asm.h`, verifying inline assembly constructs remain usable through PCH. Important symbols are `call_f()` and `call_clobbers()`. Dependencies/integration: inline asm parsing stored in PCH, x86 target required. Risk/study note: functionality lives in the header fixture; this TU just forces deserialization/use.

## `sources/llvm-project/clang/test/PCH/asm.h`
Purpose: inline-asm fixture covering operand constraints, symbolic names, `asm volatile goto`, labels, and clobber spellings. Important symbols are `f()` and `clobbers()`. Dependencies/integration: GNU asm AST serialization, x86 register/clobber parsing. Risk/study note: clobber spellings like `"ax"`, `"%ax"`, and `"#ax"` are intentionally varied to stress normalization.

## `sources/llvm-project/clang/test/PCH/attrs-PR8406.c`
Purpose: regression ensuring aligned field attributes survive PCH into LLVM IR. Important symbol is `struct Bar { int buffer[123] __attribute__((__aligned__(512))); }`, with `foo()` just forcing use. Dependencies/integration: attribute serialization and CodeGen layout/alignment emission. Risk/study note: alignment affects ABI/data layout, so silent loss would be serious.

## `sources/llvm-project/clang/test/PCH/attrs.c`
Purpose: attribute merge/overloadability test across PCH. Important symbols are `f(int)` with `visibility("default"), overloadable`, `g(int)` with `abi_tag` and `no_sanitize`, and later unmarked `float f(float); double f(double);` producing an overloadability error. Dependencies/integration: decl attribute persistence and overload rules. Risk/study note: demonstrates that imported attributes continue to affect later redeclarations.

## `sources/llvm-project/clang/test/PCH/badpch.c`
Purpose: negative test for invalid PCH file diagnostics. Important configuration is `not %clang_cc1 -include-pch` on an empty file and a directory, with `FileCheck` asserting readable error messages. Dependencies/integration: frontend validation before AST loading. Risk/study note: purely robustness-oriented; historical failures included crashes and unhelpful messages.

## `sources/llvm-project/clang/test/PCH/block-helpers.cpp`
Purpose: LLVM IR regression for block copy/destroy helper emission when block captures `__block` objects with throwing copy constructors. Important symbols are `test()`, `S::m()`, and `FileCheck` patterns for byref structs and `invoke`-based `_Block_object_assign`. Dependencies/integration: Apple blocks ABI, exception-aware copy helpers, and PCH deserialization of inline method bodies. Risk/study note: codegen is ABI-specific and sensitive to exception semantics.

## `sources/llvm-project/clang/test/PCH/block-helpers.h`
Purpose: header fixture for block-helper codegen. Important symbols are `S0` with throwing copy ctor, and `S::m()` declaring `__block S0 x, y` and capturing them in a block. Dependencies/integration: blocks lowering, byref capture structs, EH-aware helper generation. Risk/study note: throwing copy ctor is what forces the interesting `invoke` path.

## `sources/llvm-project/clang/test/PCH/blocks.c`
Purpose: consumer for block expression declarations imported from PCH. Important symbols are `do_add` and `do_scaled_add`, delegating to header-defined block-based helpers. Dependencies/integration: block literal ASTs and `__block` capture semantics through PCH. Risk/study note: simple use-site; most semantics live in the header.

## `sources/llvm-project/clang/test/PCH/blocks.h`
Purpose: blocks fixture with both plain and `__block` captures. Important symbols are `call_block`, `add`, and `scaled_add` with local `__block int scale`. Dependencies/integration: blocks parsing/codegen and PCH body serialization. Risk/study note: combines literal blocks with byref capture in a compact form.

## `sources/llvm-project/clang/test/PCH/bounds-safety-attributed-type.c`
Purpose: verifies counted-by attributed types survive PCH, AST print, and full dump. Important configuration is inclusion of `Inputs/bounds-safety-attributed-type.h`, plus `PRINT`/`DUMP` checks for `__counted_by(count)` on `fam`. Dependencies/integration: attribute serialization, pretty-printing, and imported declaration reconstruction. Risk/study note: print/dump stability is part of the contract here, not just semantic correctness.

## `sources/llvm-project/clang/test/PCH/btf_type_tag_attr.c`
Purpose: checks `btf_type_tag` attributes on pointee types survive PCH. Important symbol is `int __attribute__((btf_type_tag("tag1"))) __attribute__((btf_type_tag("tag2"))) *p;`. Dependencies/integration: target attribute serialization on AArch64. Risk/study note: multiple stacked tags ensure list ordering is preserved.

## `sources/llvm-project/clang/test/PCH/builtin-bit-cast.cpp`
Purpose: PCH round-trip test for `__builtin_bit_cast` inside a constexpr template wrapper. Important symbols are `BuiltinBitCastWrapper<T,U>` and `main()` calling `BuiltinBitCastWrapper<int>(0)`. Dependencies/integration: builtin template AST persistence. Risk/study note: simple compile-only smoke test; no semantic edge cases beyond builtin availability.

## `sources/llvm-project/clang/test/PCH/builtin-is-constant-evaluated.cpp`
Purpose: broad regression for `__builtin_is_constant_evaluated()` in globals, locals, constexpr contexts, and across C++98/11/20 with and without PCH. Important symbols are globals `a`..`e`, function `f()`, and IR checks distinguishing constant-folded globals from runtime locals. Dependencies/integration: language-mode-dependent constant evaluation, AST serialization, and CodeGen. Risk/study note: one of the richer semantic/codegen PCH tests; easy to regress by changing evaluation context rules.

## `sources/llvm-project/clang/test/PCH/builtin-macro.c`
Purpose: tests builtin macro redefinitions/undefs across PCH boundaries. Important symbols/config are redefined `__TIME__`, `__TIMESTAMP__`, undefined `__STDC_HOSTED__`, and later uses of `__DATE__`, `__TIME__`, and `__TIMESTAMP__`. Dependencies/integration: preprocessor state serialization, command-line macro overrides, and builtin macro policy. Risk/study note: comments note known `#undef` limitations, so coverage is intentionally partial.

## `sources/llvm-project/clang/test/PCH/builtins.c`
Purpose: minimal consumer ensuring a simple variadic declaration from PCH is usable. Important symbol is `hello()` calling `printf`. Dependencies/integration: ordinary function declaration deserialization. Risk/study note: mostly a sanity check.

## `sources/llvm-project/clang/test/PCH/builtins.h`
Purpose: tiny header declaring `int printf(char const *, ...);`. Dependencies/integration: used by `builtins.c` to test PCH import of a builtin-like library declaration. Risk/study note: no local complexity.

## `sources/llvm-project/clang/test/PCH/captured-stmt.cpp`
Purpose: verifies captured statements (`#pragma clang __debug captured`) survive PCH in both free and member functions. Important symbols are `foo(int&,int)`, `C::bar(int&)`, and the captured blocks that mutate references / `this->val`. Dependencies/integration: Clang internal captured-stmt AST nodes and member-context capture. Risk/study note: debug-only construct, but structurally similar to outlined capture forms used elsewhere.

## `sources/llvm-project/clang/test/PCH/case-insensitive-include.c`
Purpose: regression for PCH validity when a header is included with different case spellings on a case-insensitive filesystem, even after inode changes. Important config is copying/touching the header and including both `"case-insensitive-include.h"` and `"Case-Insensitive-Include.h"`. Dependencies/integration: file identity tracking, include canonicalization, and PCH validation. Risk/study note: only relevant on matching filesystems, hence `REQUIRES`.

## `sources/llvm-project/clang/test/PCH/chain-conversion-lookup.cpp`
Purpose: chained-PCH regression for explicit lookup of conversion operators. Important symbols are `X::operator int*`, `Y::operator int*`, `Z::operator int*`, and `main()` explicitly naming them. Dependencies/integration: chained AST merge of conversion-function declarations. Risk/study note: explicit operator lookup can fail differently from implicit conversions, so this is a useful niche test.

## `sources/llvm-project/clang/test/PCH/chain-cxx.cpp`
Purpose: comprehensive chained-PCH C++ merge test. Important symbols include overloaded `f`, namespace `ns`, primary/partial/specialized template `S`, template `TS2`, base-specifier templates, `TS3` static members/instantiations, and typedef `Integer`; the main-file `test()` uses declarations from both header phases. Dependencies/integration: chained AST merging for namespaces, overloads, template specializations, static data members, typedef redeclarations, and instantiation state. Risk/study note: broad coverage means failures here can be hard to localize without examining which phase introduced the broken update.

## `sources/llvm-project/clang/test/PCH/chain-decls.c`
Purpose: C-side consumer of the `chain-decls` headers, plus AST-print validation. Important symbols are calls to `f/g/one/two/many/noret` and uses of `struct one/two/three/many`. Dependencies/integration: chained declaration completion, attribute updates, and AST printer output. Risk/study note: `noret()` call in `int h(void)` also incidentally exercises noreturn behavior.

## `sources/llvm-project/clang/test/PCH/chain-default-argument-instantiation.cpp`
Purpose: regression for default argument instantiation in a chained PCH. Important symbols are template `rdar23810407::f`, `g(int a = f([] {}))`, `instantiate_once()`, and later `test()` calling `g<int>()` again. Dependencies/integration: lambda-containing default arguments, template instantiation timing, and update records. Risk/study note: default args are lazily instantiated, so chained ASTs must preserve deferred state.

## `sources/llvm-project/clang/test/PCH/chain-empty-initial-namespace.cpp`
Purpose: regression ensuring an initially empty namespace in one PCH layer can be reopened in a later layer. Important symbols are `namespace foo {}` in pass 1, `foo::bar()` declaration in pass 2, and call in pass 3. Dependencies/integration: namespace entity persistence even without early members. Risk/study note: empty namespaces can be optimized away accidentally.

## `sources/llvm-project/clang/test/PCH/chain-ext_vector.c`
Purpose: consumer for chained ext-vector type fixtures, checking swizzle typing. Important symbol is `int test(float4 f4) { return f4.xy; }` with expected type error mentioning `float2`. Dependencies/integration: ext-vector type identities across chained PCH layers. Risk/study note: tiny but useful because swizzle expressions embed resulting vector type.

## `sources/llvm-project/clang/test/PCH/chain-external-defs.c`
Purpose: checks chained PCH emission of tentative definitions, completed arrays, and structs into LLVM IR without duplicates. Important symbols are globals `x2`, `y2`, `incomplete_array2`, `incomplete_array3`, and later `struct S` definition; `FileCheck` prefixes verify one emission each and absence of `z`. Dependencies/integration: external definition tracking across chained ASTs and CodeGen. Risk/study note: duplication and incomplete-array completion are classic AST-file emission hazards.

## `sources/llvm-project/clang/test/PCH/chain-friend-instantiation.cpp`
Purpose: regression for friend template declarations and instantiation through chained PCH. Important symbols are `TClass`, `NS::TBaseClass`, friend function template `problematic`, alias `TStr`, and `crash` invoking `unconst<TStr>(p)`. Dependencies/integration: friend injection/lookup, template type aliases, and chained AST merge. Risk/study note: friend visibility bugs often surface only after multiple AST layers.

## `sources/llvm-project/clang/test/PCH/chain-implicit-definition.cpp`
Purpose: regression where an implicit virtual destructor definition needed after PCH chaining was previously lost. Important symbols are base `A`, derived `B` with key function `virt()`, further derived `C` requiring `~B()`, and `foo()` instantiating `C`. Dependencies/integration: implicit special member generation state across chained PCHs and vtable/key-function rules. Risk/study note: subtle because codegen/vtable placement can mask the bug.

## `sources/llvm-project/clang/test/PCH/chain-invalid-code.cpp`
Purpose: robustness test ensuring chained PCH with invalid code does not crash during later use. Important symbols are bad include `"non-existent-header.h"`, incomplete `ForwardCls` embedded by value in `B`, and `test()` with unused variable warning. Dependencies/integration: error recovery, chained AST emission with `-verify`, and later import. Risk/study note: correctness is secondary; stability under broken inputs is the goal.

## `sources/llvm-project/clang/test/PCH/chain-late-anonymous-namespace.cpp`
Purpose: regression for anonymous namespaces introduced only in later PCH layers. Important symbols are namespaces `ns`/`os`, later anonymous `x`, top-level anonymous `y`, and nested anonymous `z` inside `extern "C"` in `os`; final pass defines and uses them. Dependencies/integration: anonymous namespace identity/merging and linkage through chained ASTs. Risk/study note: anonymous namespaces rely on unique internal contexts, so late introduction is easy to mishandle.

## `sources/llvm-project/clang/test/PCH/chain-macro-override.c`
Purpose: validates final macro state after two chained preprocessing records. Important behavior is that `f()`, `g()`, and `h()` expand through the override graph, `h2()` becomes undeclared after `#undef`, `h3()` resolves to the function, and `x` is an object, not macro. Dependencies/integration: detailed preprocessing record import across chained PCHs. Risk/study note: good example of why macro-state serialization needs exact ordering.

## `sources/llvm-project/clang/test/PCH/chain-macro.c`
Purpose: minimal chained macro expansion test with AST printing. Important symbols are macro uses `FOOBAR` and `BARFOO` expanding to declarations. Dependencies/integration: preprocessing record storage in chained PCHs and later expansion in the main file. Risk/study note: any failure points to macro table import, not semantic analysis.

## `sources/llvm-project/clang/test/PCH/chain-openmp-allocate.cpp`
Purpose: chained-PCH test that an OpenMP `allocate` directive attached to global `a` survives AST printing and codegen. Important symbols are allocator handle declarations, global `int a`, and `#pragma omp allocate(a) allocator(omp_default_mem_alloc)`. Dependencies/integration: OpenMP directive state in global declarations, with/without TLS use. Risk/study note: directive attaches to a declaration defined in an earlier AST layer, so update records must preserve the association.

## `sources/llvm-project/clang/test/PCH/chain-openmp-threadprivate.cpp`
Purpose: chained-PCH test for `#pragma omp threadprivate(a)` on a global pointer defined in an earlier AST layer. Important symbols are `malloc`, `int *a = malloc(20);`, the threadprivate pragma, and `foo()` dereferencing `a`; checks differ for TLS and non-TLS lowering. Dependencies/integration: OpenMP global registration, threadprivate cached access, and codegen mode differences. Risk/study note: ABI/runtime behavior changes significantly with TLS setting, so both paths are covered.

## `sources/llvm-project/clang/test/PCH/chain-pending-instantiations.cpp`
Purpose: regression ensuring pending template instantiations survive chained PCHs into codegen. Important symbols are CRTP base `A<Derived>::get`, `B : A<B>`, `D::run()` calling `get()`, and `main()`. Dependencies/integration: queued member template instantiation across chained ASTs. Risk/study note: if pending work is dropped, codegen misses `_ZN1AI1BE3getEv`, which this test checks.

## `sources/llvm-project/clang/test/PCH/chain-predecl.h`
Purpose: Objective-C predeclaration fixture containing `@class Foo;` and `@protocol Pro;`. Dependencies/integration: forward decl serialization across chained PCHs. Risk/study note: tiny but useful because ObjC predecls are distinct AST nodes from C tags.

## `sources/llvm-project/clang/test/PCH/chain-staticvar-instantiation.cpp`
Purpose: regression for template static data member instantiation across chained PCH phases. Important symbols are `NS::TS<_Tp,__v>::value`, definition of that member, `TS<int,2> g1`, then `g2` and `g3` reading `TS<int,2>::value` in later phases. Dependencies/integration: static member instantiation/definition state and chained update records. Risk/study note: warning in main file confirms later phase is reached while earlier instantiation data remains valid.

## `sources/llvm-project/clang/test/PCH/chain-trivial.c`
Purpose: trivial smoke test that one empty PCH can be chained into another on x86. Dependencies/integration: only AST container plumbing. Risk/study note: no consumer TU; success is absence of tooling failure.

## `sources/llvm-project/clang/test/PCH/chain-typo-corrections.cpp`
Purpose: regression for typo correction across chained PCH. Important symbols are forward-declared `struct Test` inside class `S` method parameter, then bad use `::Tesy *p;` expecting suggestion `Test`. Dependencies/integration: typo-correction lookup using declarations from prior AST layers. Risk/study note: user-facing diagnostic quality test.

## `sources/llvm-project/clang/test/PCH/changed-files.c`
Purpose: disabled/XFAIL regression documenting that using a PCH after its source header changed should report “modified”. Important symbols are macro uses `m0`/`m1` and shell script manipulating header contents. Dependencies/integration: PCH validation against source file changes. Risk/study note: comments note flaky stderr behavior on Windows; the test currently serves as documentation more than active coverage.

## `sources/llvm-project/clang/test/PCH/check-deserializations.cpp`
Purpose: verifies `-error-on-deserialized-decl` can target specific declarations and that unrelated ones stay lazily unloaded through chained PCH emission/use. Important symbols are `S1`, `S2` converting to `S3`, and multiple namespace-scoped `DND` variables with varying storage kinds. Dependencies/integration: ASTReader lazy deserialization policy. Risk/study note: this guards performance/laziness as much as correctness.

## `sources/llvm-project/clang/test/PCH/cli-macro.c`
Purpose: ensures command-line macros not present during PCH creation do not spuriously warn as unused when present during import. Important config is `-Wunused-macros -Dunused=1`. Dependencies/integration: preprocessor bookkeeping across PCH boundaries. Risk/study note: tiny behavioral check for a subtle user-facing warning policy.

## `sources/llvm-project/clang/test/PCH/cmdline-include.c`
Purpose: validates PCH interaction with `-include` on the command line, whether the PCH already included one header or the TU adds one after import. Important symbol is `int g = x1 + x2;`. Dependencies/integration: include ordering and command-line include replay. Risk/study note: good sanity test that PCH does not swallow later `-include`s.

## `sources/llvm-project/clang/test/PCH/cmdline-include1.h`
Purpose: fixture defining enum constant `x1`. Dependencies/integration: used in command-line include ordering tests. Risk/study note: trivial.

## `sources/llvm-project/clang/test/PCH/cmdline-include2.h`
Purpose: fixture defining enum constant `x2`. Dependencies/integration: companion to `cmdline-include1.h`. Risk/study note: trivial.

## `sources/llvm-project/clang/test/PCH/codegen.cpp`
Purpose: ensures codegen/debuginfo options used for module-like PCH containers behave the same for direct PCH emission and later TU use. Important config is `-fmodules-codegen` vs `-fmodules-debuginfo`, `-building-pch-with-obj`, optional `-fpch-instantiate-templates`, and checks for emitted function `f1` versus type debug info. Dependencies/integration: AST container-as-object-file mode, debug info emission strategy, and template instantiation timing. Risk/study note: this is option-interaction coverage, not semantic source coverage.

## `sources/llvm-project/clang/test/PCH/coroutines.cpp`
Purpose: PCH round-trip test for coroutines syntax and dependent coroutine constructs. Important symbols are minimal `std::coroutine_traits` and `coroutine_handle`, `suspend_always`, templates `f`, `f2`, `f3`, overloaded `operator co_await`, and `g()` instantiating some paths. Dependencies/integration: coroutine AST nodes, promise lookup, dependent `co_await`, `co_yield`, and `co_return` serialization. Risk/study note: intentionally minimal runtime model; only syntax/AST correctness matters.

## `sources/llvm-project/clang/test/PCH/crash-12631281.cpp`
Purpose: reduced regression for a use-after-free during template-related PCH handling. Important symbols are malformed `is_convertible`/`pair` templates, `__equal_range`, `equal_range`, and class `A::range()` triggering the instantiation error chain. Dependencies/integration: template substitution failure notes and PCH safety under erroneous templates. Risk/study note: expected compile errors are intentional; survival without memory bugs is the value.

## `sources/llvm-project/clang/test/PCH/cxx-alias-decl.cpp`
Purpose: tests alias declarations imported from PCH remain equivalent and redeclarable. Important symbols are explicit instantiation `template struct T<S>;`, object `C<A>::A<char> a;`, and repeated alias declarations `using T1/T2 = ...` matching header aliases. Dependencies/integration: alias template deserialization and type equality. Risk/study note: later local aliases intentionally shadow/redeclare header aliases to confirm canonicalization.

## `sources/llvm-project/clang/test/PCH/cxx-alias-decl.h`
Purpose: alias-template fixture. Important symbols are `struct S`, template `T` with nested alias `A`, namespace-scope alias `A = int`, and alias templates `B/C/D`. Dependencies/integration: used to test alias persistence and template nested-name lookup. Risk/study note: compact but touches several alias forms.

## `sources/llvm-project/clang/test/PCH/cxx-attrs-packexpansion.cpp`
Purpose: regression for pack expansion inside `alignas(Types...)` surviving PCH. Important symbol is `template<typename T, typename... Types> struct static_variant { alignas(Types...) T storage[10]; };` and later instantiations with empty packs. Dependencies/integration: attribute pack expansion in templates and AST serialization. Risk/study note: empty pack behavior is often a corner case.

## `sources/llvm-project/clang/test/PCH/cxx-chain-function-template.cpp`
Purpose: no-crash regression for function-template reuse across chained PCH layers. Important symbols are `cast<T,U>` using `reinterpret_cast<T&>(u)`, `test1`, templated `test2`, and final `test3`. Dependencies/integration: function template deserialization and dependent instantiation across AST layers. Risk/study note: success criterion is stability, not semantics.

## `sources/llvm-project/clang/test/PCH/cxx-char-literal.cpp`
Purpose: ensures character literal spellings/types are preserved when printing a PCH AST. Important symbols are globals `a`..`e` using ordinary, wide, UTF-8, UTF-32, and UTF-16 char literals. Dependencies/integration: literal token/semantic serialization and AST pretty-printing. Risk/study note: especially relevant for `u8` under evolving language rules.

## `sources/llvm-project/clang/test/PCH/cxx-constexpr.cpp`
Purpose: regression for constexpr-related const initialization state imported from PCH under C++98 and C++11. Important symbols are `extern const int a; const int b = a;` then later `const int a = 5; typedef int T[b];`. Dependencies/integration: value-dependence/ICE tracking across AST files and language modes. Risk/study note: `b` is not a constant expression in this setup, and that fact must survive serialization.

## `sources/llvm-project/clang/test/PCH/cxx-dependent-sized-ext-vector.cpp`
Purpose: checks dependent `ext_vector_type(N)` aliases retain template-dependent semantics through PCH. Important symbol is `template<typename T, int N> using vec = T __attribute__((ext_vector_type(N)));`, with later instantiation `vec<float,0>`. Dependencies/integration: attribute arguments dependent on non-type template params. Risk/study note: the failure intentionally appears only at instantiation time.

## `sources/llvm-project/clang/test/PCH/cxx-explicit-specifier.cpp`
Purpose: large regression for C++20 `explicit(bool)` on constructors, conversion functions, deduction guides, and inheriting constructors through PCH. Important symbols span namespaces `inheriting_constructor`, `basic`, `templ`, and `guide`, with AST-print checks and expected overload-resolution diagnostics after import. Dependencies/integration: evaluated explicit specifiers, CTAD, conversion ranking, template dependence, and inheriting-constructor propagation. Risk/study note: high semantic density; this is one of the strongest C++20 PCH stress tests in the set.

## `sources/llvm-project/clang/test/PCH/cxx-exprs.cpp`
Purpose: PCH test for C++11 expression forms around `new` and array-new. Important symbols are template class `New<T>::clone()`, variadic `arr_new`, and use sites `clone_new` / `use_arr_new`. Dependencies/integration: copy-construction in `new`, braced array-new with pack expansion, and template body serialization. Risk/study note: simple API, but `new int[]{v...}` is a historically tricky AST form.

## `sources/llvm-project/clang/test/PCH/cxx-for-range.cpp`
Purpose: consumer for range-for ASTs imported from PCH, plus its own repeated patterns. Important symbols are `h()`, `f()`, `g<int>()`, and nested range-based fors over arrays, member `begin/end`, ADL `begin/end(T)`, and `using NS::U`. Dependencies/integration: range-for lowering and lookup forms through PCH. Risk/study note: exercises all main begin/end discovery modes in one compact pattern.

## `sources/llvm-project/clang/test/PCH/cxx-for-range.h`
Purpose: header defining the range-for fixtures. Important symbols are `S`, `T`, `NS::U`, corresponding `begin/end` overloads, function `f()`, and template `g()`. Dependencies/integration: member vs free `begin/end`, ADL, and templates. Risk/study note: nested loops force repeated deserialization of range-for subnodes.

## `sources/llvm-project/clang/test/PCH/cxx-friends.cpp`
Purpose: consumer validating friend declarations imported from PCH affect access and lazy deserialization correctly. Important symbols are `class F` accessing `A::x`, template `PR12585::future_base::setter` accessing `promise<T*>::k`, global `k`, and `Lazy::S *p;`; `-error-on-deserialized-decl doNotDeserialize` ensures an unrelated friend is not loaded. Dependencies/integration: friend access, nested friend templates, and lazy AST loading. Risk/study note: mixes correctness with deserialization-performance constraints.

## `sources/llvm-project/clang/test/PCH/cxx-friends.h`
Purpose: friend-declaration fixture. Important symbols are `A` befriending `F`, `future_base::setter` as friend of `promise`, `Lazy::S` befriending `doNotDeserialize`, and libc++-style `std::valarray` / `begin` friend templates. Dependencies/integration: friend injection, access control, and module/PCH serialization. Risk/study note: comments record prior crashes with modules, so robustness matters here.

## `sources/llvm-project/clang/test/PCH/cxx-functions.cpp`
Purpose: consumer for imported C++ function declaration with dynamic exception spec. Important symbol is `test_foo()` calling `foo()`. Dependencies/integration: legacy exception-spec AST round-trip under `%std_cxx98-`. Risk/study note: dynamic exception specs are legacy syntax, so this guards older-mode support.

## `sources/llvm-project/clang/test/PCH/cxx-functions.h`
Purpose: declares `void foo() throw( int, short, char, float, double );`. Dependencies/integration: dynamic exception-spec serialization. Risk/study note: long throw list provides a nontrivial exception-spec AST.

## `sources/llvm-project/clang/test/PCH/cxx-implicit-moves.cpp`
Purpose: regression for implicit move/copy behavior in a small POD-like struct imported via PCH. Important symbols are `NSSize`, `NSMakeSize`, and `test()` using returned struct fields. Dependencies/integration: inline function bodies, aggregate init, and copy elision/move semantics through PCH. Risk/study note: historical PR suggests subtle special-member handling.

## `sources/llvm-project/clang/test/PCH/cxx-invalid-destructor.cpp`
Purpose: validates Clang can import a PCH built with compiler errors and use it without revalidating, specifically for an invalid destructor declaration. Important symbol is global `Foo f;`. Dependencies/integration: `-fallow-pch-with-compiler-errors` and `-fno-validate-pch`. Risk/study note: this is a robustness path; the AST is knowingly invalid.

## `sources/llvm-project/clang/test/PCH/cxx-invalid-destructor.h`
Purpose: invalid-class fixture where `Foo` declares `~Base();` instead of `~Foo();`. Dependencies/integration: used solely to create a broken PCH. Risk/study note: intentionally ill-formed.

## `sources/llvm-project/clang/test/PCH/cxx-key-functions.cpp`
Purpose: regression ensuring deserializing a key function after the key-function table resizes still works. Important symbols are many `S00`..`S69` parameter types plus `Test::f(...)` and out-of-line `Test::g()`. Dependencies/integration: C++ ABI key-function tracking and ASTReader internal tables. Risk/study note: test is engineered to force resizing pressure, not semantic complexity.

## `sources/llvm-project/clang/test/PCH/cxx-mangling.cpp`
Purpose: checks mangling stability for unnamed struct types inside another struct after PCH import. Important symbols are `struct A { struct {int a;} a; struct {int b;} b; }`, template `f(T)`, and `g(A)` calling `f(a.b)` then `f(a.a)` with distinct mangled names. Dependencies/integration: Itanium mangling for unnamed members and PCH type identity. Risk/study note: anonymous subobject mangling is easy to regress if type numbering changes.

## `sources/llvm-project/clang/test/PCH/cxx-member-init.cpp`
Purpose: tests default member initializers, aggregate/value init, and anonymous member structs through PCH. Important symbols are global `n`, `struct S` with `p = &m`, `m = n`, `that = this`, template `X { T t{0}; }`, and `m_t` with anonymous struct member. Dependencies/integration: member initializer ASTs, `this` in default initializers, template instantiation, and new-expression codegen. Risk/study note: default member initializers capture declaration order and object context, so serialization must be precise.

## `sources/llvm-project/clang/test/PCH/cxx-method.cpp`
Purpose: consumer defining methods/conversions declared in `Inputs/cxx-method.h`. Important symbols are `S::m`, `S::operator char*`, `S::operator const char*`, and copy construction of derived `T`. Dependencies/integration: out-of-line method definition matching imported declarations. Risk/study note: also exercises inherited copy construction from a const base object.

## `sources/llvm-project/clang/test/PCH/cxx-ms-function-specialization-class-scope.cpp`
Purpose: MS extension regression for explicit specialization of member function templates within class scope through PCH. Important symbols are `B<char>`, `f(ptr)`, `f<int>(99)`, and overload `f(100)`. Dependencies/integration: `-fms-extensions`, template/member specialization lookup, and warning persistence. Risk/study note: nonstandard extension semantics are the focus.

## `sources/llvm-project/clang/test/PCH/cxx-ms-function-specialization-class-scope.h`
Purpose: class-template fixture using Microsoft-only in-class explicit specializations. Important symbols are template ctor `B(U)`, specialized ctor `B(int)`, template member `f(U)`, specialized `f(int)`, and ordinary overload `f(int)`. Dependencies/integration: MS extension parsing and overload resolution. Risk/study note: warnings are expected and are part of the behavior being preserved.

## `sources/llvm-project/clang/test/PCH/cxx-namespaces.cpp`
Purpose: consumer ensuring namespace lookups imported from PCH stay clean. Important symbols are `N::x`, overloaded `N::f`, and AST lookup dump checks showing only two `f` declarations in `N`. Dependencies/integration: anonymous namespace member import and lookup table rebuilding. Risk/study note: lookup dumps catch duplicate insertion bugs that normal compilation may hide.

## `sources/llvm-project/clang/test/PCH/cxx-namespaces.h`
Purpose: namespace fixture with anonymous namespace member and overload set. Important symbols are `namespace N { namespace { int x; } void f(); void f(int); }`. Dependencies/integration: namespace + anonymous namespace linkage in PCH. Risk/study note: anonymous namespace content should not pollute normal namespace overload counts.

## `sources/llvm-project/clang/test/PCH/cxx-offsetof-base.cpp`
Purpose: smoke test that a PCH containing `__builtin_offsetof` through a base subobject loads successfully. Dependencies/integration: C++ offsetof rules on inherited members. Risk/study note: content lives in the header.

## `sources/llvm-project/clang/test/PCH/cxx-offsetof-base.h`
Purpose: fixture defining `Base`, `Derived : Base`, and `int o = __builtin_offsetof(Derived, x);`. Dependencies/integration: builtin offset computation across base-class member access. Risk/study note: offset-of-base-member is a specialized AST form.

## `sources/llvm-project/clang/test/PCH/cxx-recovery-expr.cpp`
Purpose: robustness test for recovery ASTs inside a PCH. Important symbols are `int func(int); int s = func();` where call is ill-formed due to missing argument, but PCH is built with `-frecovery-ast`. Dependencies/integration: error-recovery nodes surviving PCH import and later codegen. Risk/study note: this is deliberately erroneous input.

## `sources/llvm-project/clang/test/PCH/cxx-reference.cpp`
Purpose: PCH round-trip of reference typedefs, reference bindings, rvalue refs, and lifetime-extended temporaries. Dependencies/integration: reference type ASTs and initialization semantics. Risk/study note: actual declarations are in the header; the source just forces loading/IR emission.

## `sources/llvm-project/clang/test/PCH/cxx-reference.h`
Purpose: fixture declaring `LR`/`RR` typedefs, globals `lr`, `rr`, `lrlr`, `rrlr`, `lrrr`, `rrrr`, and `struct S { const int &x = 1; }`. Dependencies/integration: reference collapsing/binding and lifetime extension through PCH. Risk/study note: several exotic reference-to-reference combinations are included.

## `sources/llvm-project/clang/test/PCH/cxx-required-decls.cpp`
Purpose: verifies required global decls from a PCH are emitted in LLVM IR even if only imported. Important checks are for internal `globS`, internal `bar`, and external `glob_var`. Dependencies/integration: emission of static objects with constructors and initializers from imported declarations. Risk/study note: this guards “required decl” bookkeeping for CodeGen.

## `sources/llvm-project/clang/test/PCH/cxx-required-decls.h`
Purpose: fixture defining `struct S`, static object `globS`, `static int bar = ++ext_foo;`, and global `glob_var`. Dependencies/integration: required-emission analysis for imported decls. Risk/study note: `bar`’s initializer references an external, ensuring it is not optimized away trivially.

## `sources/llvm-project/clang/test/PCH/cxx-static_assert.cpp`
Purpose: ensures template `static_assert` diagnostics still fire after PCH import. Important symbol is `template<int N> struct T { static_assert(N == 2, "N is not 2!"); };`, later instantiated as `T<1>` and `T<2>`. Dependencies/integration: deferred template instantiation and diagnostic source retention. Risk/study note: warning/note locations are part of the check.

## `sources/llvm-project/clang/test/PCH/cxx-templates.cpp`
Purpose: very broad C++ template/PCH regression suite covering specialization kinds, dependent names, friend functions, explicit instantiation, ADL-ish cases, non-type/template-template defaults, local extern conflicts, constexpr specialization rules, and more. Important symbols span `templ_f`, `S`, `Dep`, `S3/S4`, `TS5`, `NestedExpansion`, `local_extern`, `PR34728`, `ClassScopeExplicitSpecializations`, `DependentTemplateName`, and `ClassTemplateCycle`. Dependencies/integration: essentially all template AST machinery plus codegen and lazy deserialization under plain PCH, modules, delayed parsing, and template-instantiating PCH modes. Risk/study note: this is a catch-all stress test; when it fails, isolate by namespace or feature block rather than treating it as one case.

## `sources/llvm-project/clang/test/PCH/cxx-templates.h`
Purpose: massive template fixture for the prior file. Important symbols include primary/partial/explicit class templates, member templates, friends, extern templates, nested expansions, variable templates inside class scope, specialization-location cases, and cyclic template dependencies. Dependencies/integration: template parsing, specialization tracking, constexpr/static data, and lazy instantiation. Risk/study note: many sections are reduced bug repros; comments identify the bug class.

## `sources/llvm-project/clang/test/PCH/cxx-trailing-return.cpp`
Purpose: checks that trailing-return typedef forms survive PCH and still conflict correctly with incompatible redefinitions. Important symbols are `typedef auto f() -> int; typedef int g();` followed by bad `typedef void f; typedef void g;`. Dependencies/integration: function type serialization and typedef redefinition rules. Risk/study note: useful for distinguishing sugar from canonical type identity.

## `sources/llvm-project/clang/test/PCH/cxx-traits.cpp`
Purpose: validates both user-defined trait-like identifiers and builtin type-trait expressions remain usable after importing a PCH that intentionally shadows builtin spellings. Important symbols are namespace `n` wrappers like `__is_pod`, `is_trivially_constructible`, and many direct builtin trait expressions. Dependencies/integration: parser keyword-vs-identifier mode switching and builtin trait evaluation. Risk/study note: header warnings about exposing builtin keywords as identifiers are intentional and part of the scenario.

## `sources/llvm-project/clang/test/PCH/cxx-traits.h`
Purpose: fixture defining many structs named like builtin traits plus a wrapper using `__is_trivially_constructible`. Dependencies/integration: tests how these pseudo-keywords are tokenized/parsed before and after PCH import. Risk/study note: warnings are expected because the compiler relaxes reserved builtin names after use as identifiers.

## `sources/llvm-project/clang/test/PCH/cxx-typeid.cpp`
Purpose: consumer for imported `type_info` declarations enabling `typeid(int)`. Dependencies/integration: `typeid` AST nodes and libc++-independent type_info definitions through PCH. Risk/study note: very small; the header carries the interesting declarations.

## `sources/llvm-project/clang/test/PCH/cxx-typeid.h`
Purpose: minimal replacement for `<typeinfo>`. Important symbols are `std::type_info`, `std::bad_cast`, and `std::bad_typeid`. Dependencies/integration: enough RTTI declarations to parse `typeid`. Risk/study note: no implementations needed because compilation is syntax-only.

## `sources/llvm-project/clang/test/PCH/cxx-using.cpp`
Purpose: verifies using-declaration-imported overload sets behave correctly. Important symbols are `D s; s.f();` expecting no matching member because `D` exposes `B::f(char)` and `D::f(int)` only. Dependencies/integration: using-declaration serialization and overload resolution. Risk/study note: note references into the header confirm imported candidates are visible.

## `sources/llvm-project/clang/test/PCH/cxx-using.h`
Purpose: simple overload-set fixture with `struct B { void f(char); }; struct D : B { using B::f; void f(int); };`. Dependencies/integration: using-declaration import. Risk/study note: trivial but catches missed base-member import.

## `sources/llvm-project/clang/test/PCH/cxx-variadic-templates-with-default-params.cpp`
Purpose: regression that default template arguments before a parameter pack survive PCH. Important symbols are forward declaration and definition of `dummy<unsigned T=123, unsigned... U>`, then `dummy<> x;`. Dependencies/integration: variadic template parameter default serialization. Risk/study note: historically easy to drop defaults preceding packs.

## `sources/llvm-project/clang/test/PCH/cxx-variadic-templates.cpp`
Purpose: PCH test for variadic templates, template-template packs, and nondependent parameter packs. Important symbols are `shared_ptr::allocate_shared`, `outer<int,int>::inner<...>`, `take_nondependent_pack`, and `take_nondependent_pack_2`. Dependencies/integration: variadic template ASTs, pack expansion in type and non-type positions, and codegen/ast-dump round-trip. Risk/study note: nondependent packs are a common serialization edge case.

## `sources/llvm-project/clang/test/PCH/cxx-variadic-templates.h`
Purpose: header providing the variadic template fixtures named above. Dependencies/integration: pack expansion in member templates, nested templates, alias templates, and function parameters. Risk/study note: compact but diverse pack usage.

## `sources/llvm-project/clang/test/PCH/cxx0x-default-delete.cpp`
Purpose: regression for defaulted/deleted special members through PCH. Important symbols are `foo` with defaulted ctor and deleted `bar`, `baz` with deleted dtor, `quux` with private defaulted dtor, and `A` with defaulted copy ctor plus templated ctor used in triviality static_asserts. Dependencies/integration: deleted/defaulted member state, access control, and type-trait evaluation. Risk/study note: special-member properties must persist exactly or the trait assertions change.

## `sources/llvm-project/clang/test/PCH/cxx0x-delegating-ctors.cpp`
Purpose: ensures delegating-constructor cycle detection survives PCH. Important symbols are `foo(int):foo()`, `foo(bool):foo('c')`, `foo(char):foo(true)`, and out-of-line `foo::foo():foo(1)` forming the cycle. Dependencies/integration: constructor delegation graph serialization and diagnostic notes. Risk/study note: cycle reporting requires preserved source edges, not just “invalid” bits.

## `sources/llvm-project/clang/test/PCH/cxx11-constexpr.cpp`
Purpose: C++11 constexpr/literal-type round-trip test. Important symbols are `B`, `C`, `D`, constexpr variable `value`, template `plus_seven`, and later static_asserts plus expected errors for non-literal `C` and default-constructed non-constexpr `B`. Dependencies/integration: constexpr constructor flags, literal-type checks, and template constexpr evaluation. Risk/study note: mixes success and failure paths.

## `sources/llvm-project/clang/test/PCH/cxx11-enum-template.cpp`
Purpose: regression for enum class values depending on template type `T()` surviving PCH. Important symbols are `S<T>::E::e`, instantiated as `S<int>`, `S<long>::E`, `S<double>::E`, and `S<char>`. Dependencies/integration: template instantiation of scoped-enum enumerators and constant expression conversion diagnostics. Risk/study note: double-to-int conversion failure is intentionally deferred to use.

## `sources/llvm-project/clang/test/PCH/cxx11-exception-spec.cpp`
Purpose: chained-PCH test for `noexcept(expr)` on function templates and defaulted constructors. Important symbols are `template<int n> int f() noexcept(n % 2)`, `g`, and `A` with defaulted ctors in phase 2, then final static_asserts on `noexcept(f<0>())` and `f<1>()`. Dependencies/integration: dependent exception-spec instantiation and update records across chained ASTs. Risk/study note: exception specs are part of type identity, so delayed completion matters.

## `sources/llvm-project/clang/test/PCH/cxx11-inheriting-ctors.cpp`
Purpose: exercises inheriting constructors through direct includes and chained PCH update records. Important symbols are `Base(int)` and templated `Base(T)`, plus `Test`, `Test2<T>`, and `Test3<B>` using `using Base::Base`/`using B::B`. Dependencies/integration: inheriting-constructor synthesis, template specializations, and debug dumps. Risk/study note: update-record path matters because synthesized constructors may appear after initial AST emission.

## `sources/llvm-project/clang/test/PCH/cxx11-statement-attributes.cpp`
Purpose: imports the statement-attribute template header and confirms warning emission on instantiation still references the header lines. Important symbol is `g(int n) { f<1>(n); }`. Dependencies/integration: instantiation-time warning generation from PCH-resident statement attributes. Risk/study note: this is a diagnostics location test more than a semantic one.

## `sources/llvm-project/clang/test/PCH/cxx11-user-defined-literals.cpp`
Purpose: tests user-defined literal operator availability and dependent use through PCH. Important symbols are `operator"" _foo`, template `f(T) -> decltype(t + ""_foo)`, and later `j`, `k`, `l`, `m`. Dependencies/integration: UD-literal lookup, decltype-based substitution, and template error notes. Risk/study note: failure for `f(S())` is intentional SFINAE/substitution coverage.

## `sources/llvm-project/clang/test/PCH/cxx14-decltype-auto.cpp`
Purpose: verifies `decltype(auto)` function templates can be stored in PCH and then instantiated in codegen. Important symbols are `template <typename T> constexpr decltype(auto) test(T)`, class `A`, and `auto s = test(A());`. Dependencies/integration: C++14 deduced return types via PCH. Risk/study note: compile/codegen-only smoke test.

## `sources/llvm-project/clang/test/PCH/cxx17-deduction-guide-decl.cpp`
Purpose: tests explicit constructor plus CTAD through PCH. Important symbols are `RP47219::Some<T>`, typedef `MyInt`, `Foo`, and `ParseNatural()` invoking `Some(Foo(), 1)`. Dependencies/integration: deduction guide synthesis from constructors in C++17. Risk/study note: minimal but enough to ensure generated guides survive PCH.

## `sources/llvm-project/clang/test/PCH/cxx1y-decltype-auto.cpp`
Purpose: regression for `decltype(auto)` and bit-field references through PCH. Important symbols are template `f(T t)` with `auto`/`decltype(auto)` locals and later instantiation with `struct Z { int x : 5; }`. Dependencies/integration: deduced reference type rules and bit-field binding diagnostics. Risk/study note: the failing `decltype(auto) d = (t.x);` path is the interesting one.

## `sources/llvm-project/clang/test/PCH/cxx1y-deduced-return-type.cpp`
Purpose: chained-PCH regression for deduced return type update records. Important symbols are `auto &f(int&)`, template `decltype(auto) g(T&)`, phase-2 definition of `f`, and final `int &k = g(n);`. Dependencies/integration: return type completion after initial declaration in a prior AST layer. Risk/study note: without the update record, `g` cannot type-check its call to `f`.

## `sources/llvm-project/clang/test/PCH/cxx1y-default-initializer.cpp`
Purpose: chained-PCH test for default member initializers, aggregate init, constexpr constructors, and delayed instantiation of template member initializers. Important symbols are structs `A`, `B`, template `C<T>`, helper `make`, phase-2 `C<int> ci;`, and final static_asserts. Dependencies/integration: initializer ASTs, constexpr evaluation, designated initializers warnings, and update-record creation from later instantiation. Risk/study note: `C<int>::c` is instantiated only in phase 2, specifically to test update propagation.

## `sources/llvm-project/clang/test/PCH/cxx1y-init-captures.cpp`
Purpose: regression for lambda init-captures and template-dependent lambda bodies through PCH. Important symbols are global `counter = [a(0)]() mutable { return a++; }`, template `f(T t) { [t(t)] { int n = t; }(); }`, and later calls including failing `f("foo")`. Dependencies/integration: init-capture AST nodes, mutable lambdas, and substitution diagnostics. Risk/study note: init-capture names shadowing params is a subtle parsing/lookup case.

## `sources/llvm-project/clang/test/PCH/cxx1y-variable-templates.cpp`
Purpose: large chained-PCH regression for variable templates, explicit specializations, extern templates, type-mismatched redeclarations, and partial specializations. Important symbols span `var0a/var0b`, namespaces `join`, `spec`, `spec_join1`, and their explicit/partial specializations across three phases. Dependencies/integration: variable template ASTs, specialization merging, constexpr values, and chained update records. Risk/study note: many branches are behind `ERROR`; this file doubles as positive and negative coverage.

## `sources/llvm-project/clang/test/PCH/cxx1z-aligned-alloc.cpp`
Purpose: tests C++17 aligned allocation/deallocation type extraction through PCH. Important symbols are `alignas(256) struct Q`, `void *f() { return new Q; }`, template `extract` deriving the implicit `std::align_val_t` type, and later placement `new (T{16}) Q`. Dependencies/integration: implicit aligned `operator new/delete` declarations and type identity across PCH. Risk/study note: depends on compiler-generated declarations, not explicit library headers.

## `sources/llvm-project/clang/test/PCH/cxx1z-decomposition.cpp`
Purpose: regression for structured bindings through PCH, including invalid cases and constexpr use. Important symbols are template `decomp`, `struct Q`, constexpr `foo(Q&&)`, invalid `auto [noinit];`, and later `decomp(arr)` / `decomp(10)`. Dependencies/integration: structured-binding AST nodes, array/class decomposition, constexpr evaluation, and delayed diagnostic emission. Risk/study note: both positive and negative decomposition paths are covered.

## `sources/llvm-project/clang/test/PCH/cxx1z-init-statement.cpp`
Purpose: consumer for imported `if`/`switch` init-statement constexpr functions. Important symbols are `g0()` and `g1()` using static_asserts against `test_if` and `test_switch`. Dependencies/integration: C++17 init-statement AST nodes via PCH. Risk/study note: header defines the interesting constructs.

## `sources/llvm-project/clang/test/PCH/cxx1z-init-statement.h`
Purpose: fixture defining constexpr `test_if` and `test_switch` with init-statements in `if`, `else if`, and `switch`. Dependencies/integration: statement-scope declarations in control statements. Risk/study note: useful pretty-print/codegen representation check.

## `sources/llvm-project/clang/test/PCH/cxx1z-using-declaration.cpp`
Purpose: tests pack-expanded using-declarations through PCH. Important symbols are template `A : T... { using T::f ...; }`, structs `X/Y/Z`, inline `a`, and `test()` calling `a.g()` with varying arities. Dependencies/integration: C++17 pack expansion in using-decls and overload resolution after import. Risk/study note: failure on three args confirms the generated overload set is exact.

## `sources/llvm-project/clang/test/PCH/cxx20-template-args.cpp`
Purpose: regression for C++20 class-type non-type template arguments through PCH. Important symbols are global `g`, structural type `A`, variable templates `get`/`get2`, and many static_asserts comparing identities of `A{}` and designated/union-member-initialized values. Dependencies/integration: structural NTTP representation, designated initializers, member pointers, and object identity. Risk/study note: subtle because template-argument equivalence for class types is strict and serialization-sensitive.

## `sources/llvm-project/clang/test/PCH/cxx20-unevaluated-lambda.cpp`
Purpose: tests unevaluated lambda expressions in a trailing return type survive PCH. Important symbol is `template<typename T> auto f() -> decltype([]{ return T(42); });` and later `static_assert(decltype(f<int>())()() == 42);`. Dependencies/integration: lambda ASTs in unevaluated contexts and nested call operator instantiation. Risk/study note: unevaluated lambdas are a newer corner case.

## `sources/llvm-project/clang/test/PCH/cxx23-deducing-this-lambda.cpp`
Purpose: regression for C++23 explicit object parameter lambdas and by-value `*this` capture through PCH. Important symbols are `S::f()` returning `[ *this ] (this auto&&)`, inner lambda `[y](this auto&&)`, and expected errors on assigning to captured-by-copy members/locals when instantiated in `TEST`. Dependencies/integration: deducing-`this`, lambda capture dependence, and template instantiation diagnostics. Risk/study note: explicit-object-parameter lambdas are new and interact nontrivially with capture mutability.

## `sources/llvm-project/clang/test/PCH/cxx2a-bitfield-init.cpp`
Purpose: tests C++20 bit-field default member initializers through PCH. Important symbols are `S { unsigned int n : 5 = 49; }`, template `T<bool B> { int m : B ? 8 : a = 42; }`, and later static_asserts / expected error for non-constant width using global `a`. Dependencies/integration: bit-field initializer ASTs, value truncation warnings, and template-dependent widths. Risk/study note: combines two independent corner cases: narrowing-to-bitwidth and dependent width expressions.

## `sources/llvm-project/clang/test/PCH/cxx2a-compare.cpp`
Purpose: C++20 spaceship operator regression using the local `std-compare.h` model through PCH. Important symbols are constexpr `foo()`, inline `bar(int)`, struct `X` with friend `<=>`, and `baz(int)` using `<`. Dependencies/integration: three-way comparison parsing, rewritten relational operators, constexpr evaluation, and imported comparison category types. Risk/study note: good end-to-end sanity test for compare-category support without libc++.

## `sources/llvm-project/clang/test/PCH/cxx2a-concept-specialization-expr.cpp`
Purpose: verifies concept-id expressions serialize via PCH. Important symbols are variadic concept `C`, namespaced concept `n::C`, function `f()` using `(void)C<int>` forms, and `main()` repeating them. Dependencies/integration: concept references as expressions/specializations. Risk/study note: compile-only sanity check.

## `sources/llvm-project/clang/test/PCH/cxx2a-constraints-crash.cpp`
Purpose: robustness regression for constrained constructors and deduction guides, plus a malformed concept declaration after the header guard. Important symbols are concept `not_same_as`, template `subrange<Kind>` with two constrained ctors, deduction guide `subrange(R) -> subrange<42>`, and `GH99036::concept C;` expected error. Dependencies/integration: constraints parsing, guide selection, and PCH on erroneous source. Risk/study note: crash prevention under partial recovery is the main goal.

## `sources/llvm-project/clang/test/PCH/cxx2a-constraints.cpp`
Purpose: positive PCH coverage for requires-clauses and constrained placeholders. Important symbols are concept `SizedLike`, overloaded constrained `f/g/h/i`, `j(SizedLike<int> auto ...ints)`, and `template<template<SizedLike> class P> struct S1`. Dependencies/integration: concept satisfaction, constrained templates, abbreviated function templates, and template-template constraints. Risk/study note: small but broad syntax sampler.

## `sources/llvm-project/clang/test/PCH/cxx2a-defaulted-comparison.cpp`
Purpose: regression ensuring `DefaultedOrDeletedInfo` for synthesized comparisons survives PCH. Important symbols are local `std::strong_ordering`, `LookupContext::N::f<T>()` defining local operators and defaulted `<=>` in `B`, and later deleted external operators in `M` with `bool cmp = N::f<A>() < N::f<A>();`. Dependencies/integration: defaulted comparison generation, hidden friends/local operators, and rewritten comparison selection after import. Risk/study note: explicitly targets stored metadata, not just surface syntax.

## `sources/llvm-project/clang/test/PCH/cxx2a-for-init-statement.cpp`
Purpose: AST-print round-trip test for C++20 range-for with an init-statement. Important symbol is `for (int arr[3]; int n : arr) {}`. Dependencies/integration: new range-for syntax node shape in PCH printer. Risk/study note: purely syntactic/pretty-print coverage.

## `sources/llvm-project/clang/test/PCH/cxx2a-requires-expr.cpp`
Purpose: AST-print test for requires-expressions and trailing requires-clauses through PCH. Important symbols are concepts `C`, `C2`, function `f<T>()` containing nested requirements, plus templates `g`, variable template `h`, and class `i` with requires-clauses. Dependencies/integration: requires-expression AST serialization and pretty-printing. Risk/study note: printer fidelity is central here.

## `sources/llvm-project/clang/test/PCH/cxx2a-template-lambdas.cpp`
Purpose: PCH coverage for templated lambdas in C++20. Important symbols are `l1`..`l4` using type, non-type, `auto`, and template-template parameters, plus later static_asserts. Dependencies/integration: lambda closure templates and call-operator template instantiation. Risk/study note: template-template lambda parameter in `l4` is a nice corner case.

## `sources/llvm-project/clang/test/PCH/cxx_exprs.cpp`
Purpose: broad AST-dump regression for many C++ expression node kinds imported from PCH. Important symbols are globals using typedefs from `cxx_exprs.h`, plus checks for `CXXStaticCastExpr`, `CXXDynamicCastExpr`, `CXXReinterpretCastExpr`, `CXXConstCastExpr`, functional casts, bool/nullptr literals, `typeid`, and character literal variants. Dependencies/integration: AST dumping after deserializing function bodies and expression typedefs. Risk/study note: dump tests are structurally brittle but high value for AST fidelity.

## `sources/llvm-project/clang/test/PCH/cxx_exprs.h`
Purpose: fixture defining many C++ expression forms and associated `typeof` typedefs. Important symbols include `Base/Derived`, `foo(Derived*)`, `Derived::g()`, `CtorStruct`, `create_CtorStruct`, and literal globals. Dependencies/integration: broad expression AST surface, RTTI placeholders, new/delete, throw, default args, this-expr, casts, and temporary object creation. Risk/study note: dense expression sampler for AST serialization.

## `sources/llvm-project/clang/test/PCH/cxx_paren_init.cpp`
Purpose: codegen regression for PCH round-trip of C++20 parenthesized aggregate/array/union initialization. Important symbols are global `S s = foo(1, 2);`, `U u = baz(3);`, and `bar(int,int)` with `int arr[4](i, j);`, with IR checks on zero-filling remaining array elements. Dependencies/integration: parenthesized init semantics and CodeGen. Risk/study note: array paren-init was a newer language feature and easy to mishandle.

## `sources/llvm-project/clang/test/PCH/cxx_paren_init.h`
Purpose: fixture defining `struct S`, union `U`, constexpr `foo`/`baz`, and `bar` using array paren-init. Dependencies/integration: C++20 paren-init ASTs. Risk/study note: union and array forms are both covered.

## `sources/llvm-project/clang/test/PCH/datetime.c`
Purpose: checks that building a PCH using `__DATE__` or `__TIME__` emits the expected warning. Important symbol is `const char *p = __DATE__;`. Dependencies/integration: PCH reproducibility metadata and builtin macro detection. Risk/study note: warning exists because such PCHs are inherently non-reproducible/time-sensitive.

## `sources/llvm-project/clang/test/PCH/debug-info-limited-struct.c`
Purpose: ensures a struct imported from PCH still gets a full debug type, not just a forward declaration, under `-debug-info-kind=limited`. Dependencies/integration: DWARF type emission from imported ASTs. Risk/study note: debug info quality can silently regress without affecting codegen.

## `sources/llvm-project/clang/test/PCH/debug-info-limited-struct.h`
Purpose: fixture defining `struct foo { int i; };` and `func()` touching it. Dependencies/integration: enough use to require debug info for the full type. Risk/study note: simple by design.

## `sources/llvm-project/clang/test/PCH/debug-info-pch-container-path.c`
Purpose: asserts that debug info embedded in an object-format PCH container uses mapped source/build paths correctly. Important config is `-fmodule-format=obj`, `-fdebug-prefix-map`, `-fdebug-compilation-dir`, and `-mllvm -debug-only=pchcontainer`. Dependencies/integration: DICompileUnit/DIFile path generation for PCH containers. Risk/study note: path hygiene/reproducibility rather than semantic correctness.

## `sources/llvm-project/clang/test/PCH/debug-info-pch-path.c`
Purpose: validates `splitDebugFilename` and DIFile directory handling when including relative or absolute PCH paths. Important configurations cover same-directory relative, subdirectory relative, and absolute PCH usage. Dependencies/integration: debug info references to imported PCH containers. Risk/study note: path formatting varies with invocation style, so all three cases are pinned down.

## `sources/llvm-project/clang/test/PCH/decl-attrs.cpp`
Purpose: regression for declaration attributes attached to templates surviving PCH without causing deserialization cycles. Important symbols are `preferred_name::X` with `clang::preferred_name(Y/Z)` and `aligned::X1/X2` using `alignas(Y1*)`/`alignas(Y2*)`; later code checks diagnostics and `alignof`. Dependencies/integration: template attributes referencing aliases of the same template family. Risk/study note: self-referential attribute graphs are the subtle part.

## `sources/llvm-project/clang/test/PCH/decl-in-prototype.c`
Purpose: ensures an enum declared in a function prototype is serialized somehow and later usable from imported inline function `f`. Important symbol is `static inline int f(enum { x, y } p) { return y; }`. Dependencies/integration: local enum declarations inside parameter lists. Risk/study note: prototype-scoped decls are unusual and easy to miss in serialization.

## `sources/llvm-project/clang/test/PCH/dedup_types.cpp`
Purpose: smoke test for `__builtin_dedup_pack` in alias templates through PCH, with and without template instantiation during PCH build. Important symbols are alias `TypePackDedup`, `TypeList`, `X<i>`, and `fn1()` instantiations. Dependencies/integration: pack deduplication builtin and alias template substitution. Risk/study note: compile-only, but builtin support is niche.

## `sources/llvm-project/clang/test/PCH/default-argument-with-immediate-calls.cpp`
Purpose: regression for C++20 immediate function calls appearing in default arguments and default member initializers across PCH. Important symbols are `consteval int immediate();`, `regular_function`, `S::a = immediate() + regular_function()`, and `f(int arg = immediate())`. Dependencies/integration: consteval call tracking, delayed definition of `immediate`, and use after import. Risk/study note: immediate-call validation timing is subtle.

## `sources/llvm-project/clang/test/PCH/delayed-pch-instantiate.cpp`
Purpose: ensures template instantiations triggered during PCH build are delayed if the definition is only available in the consuming TU. Important symbols are `A::foo() { bar<0>(); }`, declaration-only `template<int N> void bar();`, later definition of `A::bar`, and `test(A*)`. Dependencies/integration: deferred instantiation queues across PCH boundary and CodeGen. Risk/study note: if Clang instantiates too early, it would fail or lose the body.

## `sources/llvm-project/clang/test/PCH/delayed-template-parsing.cpp`
Purpose: matrix test that delayed template parsing mode is compatible between PCH producer and consumer. Important symbol is template `successor(T)` and later `int x = successor(42);`. Dependencies/integration: MS-style delayed parsing state stored in PCH. Risk/study note: correctness criterion is simply that all producer/consumer combinations compile.

## `sources/llvm-project/clang/test/PCH/delayed-template-with-pragma-pack.cpp`
Purpose: regression that delayed template parsing preserves `#pragma pack` stack semantics inside a function template through PCH. Important symbols are template `function<I>()`, several local packed structs, `#pragma pack(push/pop, slot1)`, and `consume(sizeof(...))` calls checked in IR. Dependencies/integration: Windows/MSVC target, delayed parsing, local pragma state inside templates, and codegen. Risk/study note: template body deferral must not lose pragma stack mutations.

## `sources/llvm-project/clang/test/PCH/delayed-template-with-pragma.cpp`
Purpose: regression for template bodies containing Clang/OpenMP/unused pragmas under delayed template parsing and PCH. Important symbols are template `a(T)`, a `#pragma clang loop unroll_count(4)` loop, `#pragma omp simd` loop, and `#pragma unused`. Dependencies/integration: pragma AST/metadata generation when template body is parsed later than PCH creation. Risk/study note: expected warning for unused `zz` proves local diagnostics still work after delayed parse.

## `sources/llvm-project/clang/test/PCH/designated-init.c`
Purpose: verifies LLVM IR is identical with and without PCH for a complicated designated-initializer header. Dependencies/integration: C designated initializer AST/codegen determinism through PCH. Risk/study note: actual semantic stress lives in the `.h` fixture.

## `sources/llvm-project/clang/test/PCH/designated-init.c.h`
Purpose: heavy designated-initializer fixture with deeply nested tables, nested compound literals, and struct subobject designators. Important symbols are `FooTable`, `struct P1/Q1`, `l1`, and `test_foo()`. Dependencies/integration: designated init serialization, nested compound literals, and repeated field overwrites. Risk/study note: depth and repeated designators are the interesting stressors.

## `sources/llvm-project/clang/test/PCH/determinism.cpp`
Purpose: ensures PCH emission is deterministic byte-for-byte even with floating-point control pragmas. Important symbols are `#pragma float_control(push/pop)` and functions `fp_control_0/1/2`. Dependencies/integration: pragma state serialization and stable AST/PCH writing. Risk/study note: determinism tests are sensitive to incidental nondeterminism in serialization order.

## `sources/llvm-project/clang/test/PCH/different-diagnostic-level.c`
Purpose: checks a PCH built with aggressive diagnostics can be consumed with `-w` and still parse/use imported decls. Important symbols are `extern int foo;` and `f()` referencing undeclared `bar` to prove parsing continued in the TU. Dependencies/integration: diagnostic-option mismatch tolerance. Risk/study note: this is about PCH compatibility policy, not semantic content.

## `sources/llvm-project/clang/test/PCH/different-linker-version.c`
Purpose: similar compatibility test, but for different `-target-linker-version` values between PCH build and use. Important symbols mirror the previous file. Dependencies/integration: non-semantic target option mismatch handling. Risk/study note: proves linker version is not encoded as a hard PCH compatibility constraint here.

## `sources/llvm-project/clang/test/PCH/dllexport-default-arg-closure.cpp`
Purpose: MS ABI codegen regression ensuring a dllexported class with a defaulted constructor argument emits the default-constructor closure thunk correctly through PCH. Important symbols are `struct __declspec(dllexport) Foo { enum E { E0 } e; Foo(E e = E0) : e(e) {} };` and the checked symbol `??_FFoo@@...`. Dependencies/integration: MS ABI constructor closure emission and PCH codegen. Risk/study note: ABI-mangling sensitive.

## `sources/llvm-project/clang/test/PCH/emit-dependencies.c`
Purpose: ensures dependency emission for a TU that includes a PCH still lists the original header dependency. Important symbol is `main()` calling `f()`, with `FileCheck` expecting `chain-decls1.h` in the depfile. Dependencies/integration: dependency scanner aware of PCH input sources. Risk/study note: build-system correctness test.

## `sources/llvm-project/clang/test/PCH/empty-def-fwd-struct.h`
Purpose: regression for forward declaration immediately followed by definition in a PCH, plus an internal object requiring constructor use. Important symbols are `struct FVector; struct FVector {}; struct FBox { FVector Min; FBox(int); };` and anonymous-namespace `InvalidBoundingBox(0)`. Dependencies/integration: type completion and internal-linkage object emission from imported PCH. Risk/study note: empty class definition after forward decl used to cause issues.

## `sources/llvm-project/clang/test/PCH/empty-with-headers.c`
Purpose: checks that a TU otherwise empty except for a prefix header/PCH does not spuriously hit the empty-translation-unit rule, while the non-included path still errors. Important configuration is recursive self-include under macros `HEADER`/`INCLUDED`. Dependencies/integration: PCH include semantics and translation-unit emptiness diagnostics. Risk/study note: clever self-include structure exists solely to differentiate the cases.

## `sources/llvm-project/clang/test/PCH/enum.c`
Purpose: consumer ensuring enum types/constants from PCH remain usable. Important symbols are `Red`, `aRoundShape`, `Triangle`, and `enum Shape s`. Dependencies/integration: enum declaration/definition serialization. Risk/study note: simple baseline.

## `sources/llvm-project/clang/test/PCH/enum.h`
Purpose: fixture defining enums `Color` and `Shape` plus global `aRoundShape = Circle;`. Dependencies/integration: enum constants and global enum vars. Risk/study note: trivial.

## `sources/llvm-project/clang/test/PCH/exprs.c`
Purpose: broad C-expression deserialization test using typedefs from `exprs.h` to force many AST node kinds. Important symbols include globals of types like `int_decl_ref`, `integer_literal`, `floating_literal`, `imaginary_literal`, `offsetOf_type`, function `printHello`, `get_from_double_array`, `get_from_designated`, and references to vector/generic-selection builtins. Dependencies/integration: C expression AST serialization under blocks mode. Risk/study note: very wide sampler; diagnostics only matter for the warning already attached in the header.

## `sources/llvm-project/clang/test/PCH/exprs.h`
Purpose: header fixture defining many C expression typedefs via `typeof(...)` and helper globals/functions. Important symbols cover decl refs, literals, unary/binary ops, offsetof, `sizeof`, array subscripts, calls, member exprs, conditional/compound literals, ext vectors, designated inits, builtin type traits, choose expr, shufflevector, convertvector, and `_Generic`. Dependencies/integration: dense AST surface for C expressions. Risk/study note: designated-init warning is intentional and must survive import.

## `sources/llvm-project/clang/test/PCH/ext_vector.c`
Purpose: consumer for ext-vector PCH fixture, checking swizzle result typing. Important symbol is `return f4.xy;` expecting `float2` type error. Dependencies/integration: ext-vector type serialization. Risk/study note: mirrors chained variant without the chain complexity.

## `sources/llvm-project/clang/test/PCH/ext_vector.h`
Purpose: simple ext-vector typedef header defining `float2` and `float4`. Dependencies/integration: used in PCH vector tests. Risk/study note: layout/type identity is target-sensitive but test is syntax-only.

## `sources/llvm-project/clang/test/PCH/external-defs.c`
Purpose: non-chained version of the external-definitions emission test. Important symbols are `x2`, `incomplete_array2`, `incomplete_array3`, and later `struct S` definition, with shell `grep` checks on emitted globals. Dependencies/integration: PCH CodeGen of tentative definitions and incomplete arrays. Risk/study note: absence of `z` remains the negative check.

## `sources/llvm-project/clang/test/PCH/external-defs.h`
Purpose: helper header defining tentative globals, incomplete arrays, `static z`, and `struct S s;`. Dependencies/integration: see previous file. Risk/study note: identical pattern to the chained fixture but simpler.

## `sources/llvm-project/clang/test/PCH/field-designator.c`
Purpose: regression that field designators naming members of anonymous structs/unions imported from PCH do not spuriously fail. Important symbols are `struct U` with nested anonymous union/struct and `static const struct U plan = { .e = 1 };`. Dependencies/integration: anonymous aggregate member lookup in designated initializers. Risk/study note: user-facing false-positive diagnostic prevention.

## `sources/llvm-project/clang/test/PCH/fixed-point-literal.c`
Purpose: AST-print regression for fixed-point literals imported from PCH. Important symbols are assignments `sf2 = sf`, `f2 = f`, `la2 = la` and checks that original literal spellings print correctly. Dependencies/integration: fixed-point literal semantic value preservation. Risk/study note: print fidelity matters here.

## `sources/llvm-project/clang/test/PCH/floating-literal.c`
Purpose: ensures floating literal semantics, especially 128-bit long double on MIPS, are serialized correctly in PCH. Important symbols are `foo = 1.0E4000L`, `bar = 1.0E300`, `wibble = 1.0E40`, with AST-print checks. Dependencies/integration: target-specific APFloat semantics in serialized ASTs. Risk/study note: historically the reader assumed PPC semantics, so target dependence is the key bug class.

## `sources/llvm-project/clang/test/PCH/for-loop-init-ternary-operator-statement.cpp`
Purpose: AST-print regression for C++ for-loop condition declarations containing ternary operators. Important symbol is `for (int i = 0; int x = i < 2 ? 1 : 0; i++)`. Dependencies/integration: statement printing after PCH import. Risk/study note: syntax-preservation test.

## `sources/llvm-project/clang/test/PCH/format-strings.c`
Purpose: checks macros building format strings remain usable through PCH with command-line macro substitution. Important symbols are `printf`, macro `LOG`, `FOOBAR`, and `foo()` calling `LOG`. Dependencies/integration: macro expansion stored/replayed around string literal concatenation. Risk/study note: format correctness is incidental; the preprocessor path is the target.

## `sources/llvm-project/clang/test/PCH/friend-template.cpp`
Purpose: regression for friend class templates imported from PCH. Important symbols are `rdar12627738::RecyclerTag`, template `Recycler`, helper `CRN`, and `Recycler<T>::Recycler()`. Dependencies/integration: friend template declarations and later class definitions in separate phases. Risk/study note: simple compile-only friend visibility check.

## `sources/llvm-project/clang/test/PCH/ftime-trace-specialization-lookup.cpp`
Purpose: robustness regression for `-ftime-trace` while deserializing many function template declarations, which previously invalidated an active specialization lookup. Important symbols are generated `g0`..`g31`, template `f(T)` calling them all, later redeclarations `template <typename T> T gN();`, and `i()` calling `f(x)`. Dependencies/integration: ftime-trace instrumentation plus ASTReader specialization maps. Risk/study note: performance tooling can perturb compiler internals; this guards that path.

## `sources/llvm-project/clang/test/PCH/functions.c`
Purpose: consumer for ordinary function declarations imported from PCH, including expected call diagnostics and noreturn preservation. Important symbols are redeclared `f0`, uses of `f1` and `g0`, and `test_abort()` calling `do_abort`. Dependencies/integration: function prototype deserialization and diagnostic notes pointing into the header. Risk/study note: local redeclaration of `f0` also checks consistency with imported prototype.

## `sources/llvm-project/clang/test/PCH/functions.h`
Purpose: simple function declaration fixture with variadic `f0`, `float *f1(float,float)`, `g0(int*)`, and `do_abort(int) __attribute__((noreturn))`. Dependencies/integration: used by `functions.c`. Risk/study note: trivial.

## `sources/llvm-project/clang/test/PCH/fuzzy-pch.c`
Purpose: validates “fuzzy” macro compatibility rules for PCH usage: some command-line macro additions are allowed, but changed/undefined macros and `-undef` mismatches are rejected with good diagnostics. Important symbols are macro-dependent type `BAR`, checks on `FOO`, and `bar = 17`. Dependencies/integration: PCH validation against preprocessor environment. Risk/study note: build-system friendly diagnostics are as important as the accept/reject behavior.

## `sources/llvm-project/clang/test/PCH/fuzzy-pch.h`
Purpose: trivial declaration `void f(int X);` used only as a header name target in fuzzy PCH tests. Dependencies/integration: essentially none. Risk/study note: content is irrelevant.

## `sources/llvm-project/clang/test/PCH/gch-probe.c`
Purpose: tests GCC-compatible `.gch` probing, including embedded-AST object files under `-gmodules`, and warning when a `.gch` file is not a Clang PCH. Important symbol is `void f(void);`. Dependencies/integration: driver/header-search probing logic. Risk/study note: no semantic AST focus.

## `sources/llvm-project/clang/test/PCH/glob-delete-with-virtual-dtor.cpp`
Purpose: consumer/codegen check for the global-delete-vs-class-delete fixture under Win32/Win64 MS ABI. Important symbols are `call_in_pch_function()`, `out_of_pch_tests()` deleting `S*` with `::delete`, and IR checks on deleting destructor branches. Dependencies/integration: MS ABI deleting destructor codegen imported from PCH. Risk/study note: very ABI-sensitive; the checked mangled names and delete-selection logic are the point.

## `sources/llvm-project/clang/test/PCH/headermap.h`
Purpose: tiny helper header with definition `int x = 17;` for headermap-related tests outside this manifest subset. Dependencies/integration: header mapping/path resolution. Risk/study note: content is intentionally simple.

## `sources/llvm-project/clang/test/PCH/headersearch.cpp`
Purpose: tests that a PCH remains usable after the original headers are moved, with diagnostics still pointing at original source locations. Important symbols are generated headers `orig_sub.h`, `orig_sub2.h`, template `tf`, and TU triggers `qq(orig_sub)`, `foo` redeclaration, and `tf<int>()`. Dependencies/integration: header search remapping, source manager paths, and instantiation notes from imported PCH code. Risk/study note: path/source-location fidelity after relocation is the key behavior.

## `sources/llvm-project/clang/test/PCH/ignored-pch.c`
Purpose: verifies `-ignore-pch` suppresses both PCH creation and PCH use across many related options, and that AST dumps differ accordingly. Important symbols are `#pragma hdrstop`, include of `Inputs/ignored-pch.h`, and `main()`. Dependencies/integration: driver/frontend option gating for all PCH-related modes. Risk/study note: broad option matrix test; failures are about command behavior, not AST semantics.

## `sources/llvm-project/clang/test/PCH/implicitly-deleted.cpp`
Purpose: smoke test that a PCH containing templates which eventually select implicitly deleted copy constructors still loads successfully. Important symbols are `move_only`, `sb`, templates `make`, `doit`, `later`, and `fn1()` calling `later<sb>()`. Dependencies/integration: implicit deletion analysis in template instantiation. Risk/study note: no diagnostics expected; previous failures were internal.

## `sources/llvm-project/clang/test/PCH/include-stream-type.cpp`
Purpose: checks `llvm-bcanalyzer` reports the correct stream type for a raw-format PCH. Important config is building a PCH from `pragma-once2-pch.h` and analyzing it. Dependencies/integration: serialized AST container metadata. Risk/study note: tooling visibility test.

## `sources/llvm-project/clang/test/PCH/include-timestamp.cpp`
Purpose: verifies header modification timestamps are embedded in PCHs by default, omitted with `-fno-pch-timestamp`, and that validation diagnostics mention mtime changes. Important configuration is copying headers, touching them, and checking bitcode `INPUT_FILE` records plus fatal errors. Dependencies/integration: PCH validation and bitcode metadata emission. Risk/study note: important for reproducibility and remote cache behavior.

## `sources/llvm-project/clang/test/PCH/late-parsed-instantiations.cpp`
Purpose: regression for late-parsed template instantiations with lambdas under delayed template parsing and PCH. Important symbols are `Trans_NS_WTF_RefPtr`, `visit`, `ArrayBuffer::data()`, and inner lambda `[](auto buffer) -> char { buffer->data(); }` with expected non-void-return warnings during instantiation. Dependencies/integration: delayed parsing, lambda instantiation, and diagnostic note chains. Risk/study note: especially sensitive on targets that tweak default FP options, hence extra i686 run.

## `sources/llvm-project/clang/test/PCH/line-directive-nofilename.c`
Purpose: verifies notes referencing declarations imported from a PCH respect `#line` directives with and without explicit filenames. Important symbols are redefinitions of `foo` and `bar` causing notes expected at `line-directive-nofilename.h:42` and `foobar.h:100`. Dependencies/integration: source manager line-note serialization. Risk/study note: diagnostics location fidelity test.

## `sources/llvm-project/clang/test/PCH/line-directive-nofilename.h`
Purpose: fixture applying `#line 42` and `#line 100 "foobar.h"` before defining `foo` and `bar`. Dependencies/integration: source-location remapping in PCH. Risk/study note: exact line numbers are the whole point.

## `sources/llvm-project/clang/test/PCH/line-directive.c`
Purpose: tests that an imported declaration with `#line` remapping still reports redefinition notes at the remapped source location. Important symbol is `double x;` conflicting with header `int x;`. Dependencies/integration: diagnostics/source locations from PCH. Risk/study note: grep-based line check keeps it focused on location, not full message text.

## `sources/llvm-project/clang/test/PCH/line-directive.h`
Purpose: fixture with `#line 25 "line-directive.c"` before `int x;`. Dependencies/integration: location remapping. Risk/study note: minimal.

## `sources/llvm-project/clang/test/PCH/local_static.cpp`
Purpose: codegen regression for mangling of local statics and local template statics across PCH. Important symbols are `test(Bar&)`, local static `s`, and `Bar::f<int>()` referencing local `static const T y = 0;` with checked mangled globals. Dependencies/integration: Itanium mangling for local entities in template contexts. Risk/study note: name mangling stability is ABI-critical.

## `sources/llvm-project/clang/test/PCH/local_static.h`
Purpose: fixture defining `class Bar` with template member `f<T>()` containing `static const T y = 0;`. Dependencies/integration: local static emission and mangling. Risk/study note: simple setup for the previous ABI test.
