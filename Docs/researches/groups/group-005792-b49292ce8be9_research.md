## `sources/llvm-project/clang/test/CodeGenCXX/nrvo.cpp`
Purpose: exhaustive CodeGen regression test for named return value optimization across plain C++, EH, and C++03/C++11 modes. Important symbols: `X`, template `Y<T>::f`, and `test0`-`test25` covering straight-line returns, branches, loops, gotos, lambdas, `if constexpr`, volatile/qualified objects, and exception paths; checks focus on `sret` use, `NRVO` flags, destructor suppression, copy-constructor fallback, landing pads, and cleanup dispatch slots. Dependencies/integration: driven by `%clang_cc1` plus `FileCheck`, with `__EXCEPTIONS`/`CXX11` feature gating and ABI-visible ctor/dtor manglings; risks/study notes: several `FIXME` comments document cases where NRVO is still missed, so this file is both a regression suite and a map of current implementation gaps.

## `sources/llvm-project/clang/test/CodeGenCXX/nullptr.cpp`
Purpose: verifies LLVM IR lowering for `nullptr` and `decltype(nullptr)` in variables, member pointers, RTTI, unions, conversions, and constexpr uses. Important symbols: `nullptr_t`, `get_nullptr`, `pr23833_*`, `PR39528::null`, and `pr137276`; checks ensure null pointer constants, no extra loads, and correct call targets. Dependencies/integration: includes `<typeinfo>` and runs with/without the experimental constant interpreter; risks/study notes: this is mainly about canonical representation and avoiding accidental materialization of `nullptr_t` storage.

## `sources/llvm-project/clang/test/CodeGenCXX/observe-noexcept.cpp`
Purpose: checks that OpenMP outlined regions preserve correct call form when terminate scopes/exceptions are active, especially for complex arithmetic and `noexcept` function pointers. Important symbols: `ffcomplex`, `foo`, `fnoexcp`, and the outlined region functions matched by `[[REGNAME*]]`; checks require plain `call`, not `invoke`, inside outlined bodies. Dependencies/integration: PowerPC64LE target, `-fopenmp`, exceptions enabled, and runtime calls such as `__kmpc_fork_call`/`__muldc3`; risks/study notes: guards against EH attribute leakage into OpenMP region codegen.

## `sources/llvm-project/clang/test/CodeGenCXX/odr-use-lookahead.cpp`
Purpose: tiny compile-only regression for parser/Sema lookahead cases that should not trigger bad odr-use handling during CodeGen setup. Important symbols: `PR43080::f` using `sizeof i<i` and `PR42861::s` used in `alignas(s)`. Dependencies/integration: no `FileCheck`; successful `-emit-llvm-only` is the assertion. Risks/study notes: primarily protects subtle front-end expression classification rather than interesting IR shape.

## `sources/llvm-project/clang/test/CodeGenCXX/operator-new.cpp`
Purpose: validates operator `new` call attributes and array-size overflow handling. Important symbols: `teste`, `f1`, `f2`; checks cover `_Znwj`/`_Znaj` declarations, `llvm.umul.with.overflow`, saturation to `-1`, and difference between sane and non-sane operator-new assumptions. Dependencies/integration: two runs toggle `-fno-assume-sane-operator-new`; risks/study notes: ABI-visible `nonnull`/`noalias` assumptions on allocation functions are the main concern.

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-and-attributes.cpp`
Purpose: ensures `optnone` dominates conflicting optimization-related attributes and remains compatible with others. Important symbols: `func1`-`func5`, `noreturn_function`, imported/exported DLL functions; checks verify shared attribute sets containing `noinline`+`optnone`, preservation of `noreturn`, and absence of `optnone` on `dllimport` decls. Dependencies/integration: MinGW/MS extensions mode. Risks/study notes: this catches invalid IR combinations like `always_inline` plus `noinline`.

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-class-members.cpp`
Purpose: extends `optnone` coverage to member functions, static methods, declarations vs out-of-line definitions, and virtual overrides. Important symbols: classes `A`, `B`, `C`, methods with `__forceinline`, `always_inline`, `noinline`, `minsize`, and virtual override variants; checks compare `[[OPTNONE]]` vs `[[NORMAL]]`. Dependencies/integration: Itanium ABI triple, MS extensions, `-O2 -disable-llvm-passes`. Risks/study notes: shows that `optnone` is attached per definition, not inherited blindly across overrides.

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-def-decl.cpp`
Purpose: tests attribute merging between declarations and definitions for free functions. Important symbols: `decl_only`, `def_only`, `def_and_decl`, `always_inline_function`, `optnone_function`, `forceinline_optnone_function`, and their callers. Dependencies/integration: verifies final IR attribute sets under Itanium/MS-extension mode. Risks/study notes: specifically guards against emitting illegal `alwaysinline`+`noinline` combinations and against inlining optnone callees into users.

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-pragma-optimize-off.cpp`
Purpose: checks that `_Pragma("clang optimize off")` propagates `optnone` into synthesized lambda call operators. Important symbols: `foo` and the generated lambda `operator()`. Dependencies/integration: relies on `-O1` so the pragma effect is observable in attributes. Risks/study notes: useful example that pragmas affect implicit functions, not only named source declarations.

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-templates.cpp`
Purpose: verifies `optnone` on template functions and on methods in primary templates vs partial specializations. Important symbols: `template_normal`, `template_optnone`, `template_normal_base`, `template_optnone_base`, and `container*` instantiation sites. Dependencies/integration: C++11, direct instantiation through ordinary calls. Risks/study notes: demonstrates that specialization definitions can add or remove `optnone` independently from the primary template.

## `sources/llvm-project/clang/test/CodeGenCXX/overload-binop-implicitconvert.cpp`
Purpose: compile-only sanity test for overloaded `operator<<` with implicit `const char*` operand use. Important symbols: class `T`, free `operator<<`, `print`, and `main`. Dependencies/integration: no `FileCheck`; emitting LLVM is itself the regression guard. Risks/study notes: minimal front-end/CodeGen integration test, mainly ensuring overload resolution does not confuse emission.

## `sources/llvm-project/clang/test/CodeGenCXX/override-bit-field-layout.cpp`
Purpose: validates record-layout override files for bit-fields on MS ABI targets across language modes. Important symbols: `S1`-`S4`; checks compare `FieldOffsets` and `Size`, notably the C++20 change for `S1`. Dependencies/integration: external `%S/Inputs/override-bit-field-layout.layout`, `-fdump-record-layouts-simple`, `-foverride-record-layout`, and multiple standard modes. Risks/study notes: ABI layout changes across standards are explicit here.

## `sources/llvm-project/clang/test/CodeGenCXX/override-layout-ms.cpp`
Purpose: checks MS record layout dumping with and without an override file, emphasizing empty-base handling and multiple vfptr-bearing bases. Important symbols: `E1`, `E2`, `Mid`, `Combine`, `VB1`, `VB2`, `Combine2`. Dependencies/integration: `%S/Inputs/override-layout-ms.layout`, `-fms-compatibility`, full `-fdump-record-layouts`. Risks/study notes: verifies ABI-facing empty-base coalescing and base ordering.

## `sources/llvm-project/clang/test/CodeGenCXX/override-layout-nameless-struct-union.cpp`
Purpose: tests overridden layouts for types that conceptually model anonymous/nameless struct/union member groupings. Important symbols: `S` and `U`, with expected `Size`, `Alignment`, and flattened `FieldOffsets`. Dependencies/integration: external layout file and simple record-layout dumping. Risks/study notes: useful for understanding how override data maps to flattened anonymous-member representation.

## `sources/llvm-project/clang/test/CodeGenCXX/override-layout-packed-base.cpp`
Purpose: verifies record-layout overrides involving packed bases and virtual inheritance. Important symbols: template `B<I>`, derived `C`, virtual-base `D`; checks assert resulting sizes and field offsets. Dependencies/integration: external packed-base layout file on i686 Windows MSVC target. Risks/study notes: ABI sensitivity is high because base packing interacts with inheritance shape.

## `sources/llvm-project/clang/test/CodeGenCXX/override-layout-virtual-base.cpp`
Purpose: checks virtual-base layout dumping under MS compatibility, including overridden placement of vbptr/vftable and empty bases. Important symbols: `S1`-`S5`, especially `S2` and `S3` with virtual `S1` base. Dependencies/integration: external override file, both simple and full layout dumps. Risks/study notes: demonstrates difference between non-virtual size (`nvsize`) and final object size when virtual bases are present.

## `sources/llvm-project/clang/test/CodeGenCXX/override-layout.cpp`
Purpose: round-trip test for dumping layouts and feeding them back via `-foverride-record-layout`, expecting identical results. Important symbols: `X0`-`X8`, macros `PACKED`/`ALIGNED16`, empty bases, virtual inheritance, bit-fields, anonymous unions, and aligned virtual classes. Dependencies/integration: multiple runs generate `%t.layouts`, diff pre/post override output, and check C++17-specific emission. Risks/study notes: this is the broadest override-layout regression and a good study entry point for serialization fidelity.

## `sources/llvm-project/clang/test/CodeGenCXX/p2085.cpp`
Purpose: tests emission rules for explicitly defaulted comparison operators defined out-of-class under C++20. Important symbols: `std::strong_ordering`, `Space`, `Water`, and their defaulted `operator<=>`/`operator==`; `Space` definitions should emit, inline `Water` definitions should not. Dependencies/integration: C++20 and mangled comparator names. Risks/study notes: focuses on when defaulted definitions become ODR-used/emitted rather than comparison semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/partial-destruction.cpp`
Purpose: exercises IR generation for partial destruction during aggregate/array initialization and cleanup under exceptions. Important symbols: namespaces `test0`-`test4`, local structs `A`/`B`, arrays, nested arrays, and placement in landing pads via `ENDVAR`/partial-destroy loops. Dependencies/integration: Darwin EH, C++03 vs C++11 differences in destructor `invoke` vs `call`. Risks/study notes: block-ordering `FIXME`s mark known ugliness, and this file is central for understanding Clang’s partially-constructed-object cleanup strategy.

## `sources/llvm-project/clang/test/CodeGenCXX/partial-init.cpp`
Purpose: regression for partial initialization of a static array containing a non-trivial member. Important symbols: `std::string`, `Foo`, `table`, and `__cxx_global_var_init`; check mainly asserts no bad `unreachable` after constructor invoke. Dependencies/integration: global initialization plus EH-enabled C++11. Risks/study notes: tiny but valuable because static initializer cleanup bugs often surface as malformed CFG.

## `sources/llvm-project/clang/test/CodeGenCXX/partitions.cpp`
Purpose: module partitions CodeGen test ensuring imported partition entities are referenced, not redefined, when compiling the primary module interface. Important symbols: `parta.cppm` exports `a`/`foo`, `partb.cppm` defines internal `b`/`bar`, `mod.cppm` imports both and exports `use`. Dependencies/integration: split-file workflow, C++20 modules, prebuilt module path, optimized and unoptimized runs. Risks/study notes: the `FIXME` says variable definitions are exported too aggressively today.

## `sources/llvm-project/clang/test/CodeGenCXX/pass-by-value-noalias.cpp`
Purpose: tests optional addition of `noalias` to indirect pass-by-value parameters for trivially copyable types. Important symbols: `Foo`, `NonTrivial`, `A`, `take` overloads, `CreateA`, `test`; checks distinguish plain trivial by-value params from non-trivial ones and show `sret` behavior on returned `A`. Dependencies/integration: ARM64 iPhoneOS target with/without `-fpass-by-value-is-noalias`. Risks/study notes: comments highlight escape/NRVO subtleties, so aliasing assumptions here are correctness-sensitive.

## `sources/llvm-project/clang/test/CodeGenCXX/pass-object-size.cpp`
Purpose: validates C++ support for `pass_object_size` across lambdas, overload resolution, delegating constructors, and variadic member/operator calls. Important symbols: namespaces `lambdas`, `addrof`, `delegate`, `variadic`; checks look for `@llvm.objectsize` at call sites and correct mangled callee selection carrying the hidden size argument. Dependencies/integration: C++11, builtin object-size lowering, implicit lambda/member ABI. Risks/study notes: especially useful for hidden-parameter propagation through nontrivial call syntaxes.

## `sources/llvm-project/clang/test/CodeGenCXX/personality.cpp`
Purpose: ensures Clang selects the right personality routine for C++ EH and SEH across targets and exception models. Important symbols: `f` with C++ catch-all and `h` with `__try/__finally`; checks cover GNU DWARF/SEH/SJLJ, MSVC, AIX, and z/OS personalities. Dependencies/integration: target triples and `-exception-model=` permutations drive all behavior. Risks/study notes: pure ABI/toolchain integration test; wrong personality breaks unwinding globally.

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-attribute-disable.cpp`
Purpose: verifies `no_field_protection` opt-out on individual pointer fields under experimental pointer-field-protection (PFP). Important symbols: non-standard-layout `S`, `ptr1`, `ptr2`, and load/store helper functions. Dependencies/integration: AArch64 Linux with experimental PFP ABI/tagging; checks key off `llvm.protected.field.ptr`. Risks/study notes: confirms per-field disabling works even when the surrounding type would otherwise be instrumented.

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-coerce.cpp`
Purpose: tests ABI coercion for PFP-instrumented structs/unions passed and returned by value, including `trivial_abi` non-trivial types. Important symbols: `Pointer`, `PointerUnion`, `TrivialAbiPointer`, and functions `pass_*`, `return_*`, `returned_*`; checks assert struct-to-`[2 x i64]` coercion, memcpy plus protected-field re-signing, and destructor handling. Dependencies/integration: experimental PFP attr/ABI/tagging on AArch64. Risks/study notes: this is an ABI-shaping test; copying/coercion bugs here would silently corrupt protected pointers.

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-load-store.cpp`
Purpose: sanity test that ordinary field and nested-field accesses on protected structs trigger PFP instrumentation. Important symbols: `Pointer`, `ArrayType`, `Array`, `Struct`, `test_pointer`, `test_struct`. Dependencies/integration: experimental tagged PFP on AArch64. Risks/study notes: narrow test, but it proves instrumentation survives nested aggregate traversal.

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-member-pointer-offsetof.cpp`
Purpose: confirms member-pointer expressions and `__builtin_offsetof` still materialize deactivation-symbol aliases for protected fields. Important symbols: protected struct `S`, `&S::ptr1`, `offsetof(S, ptr2)`, and aliases `@__pfp_ds__ZTS1S.ptr*`. Dependencies/integration: runs with and without the new constant interpreter. Risks/study notes: mostly metadata/symbol-generation coverage rather than runtime instrumentation.

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-memcpy.cpp`
Purpose: checks that trivial assignment/copy-construction of PFP-bearing classes uses raw `memcpy` plus explicit protected-field reload/store fixups. Important symbols: `ClassWithTrivialCopy`, `trivial_assign`, `trivial_copy`, and synthesized copy ctor. Dependencies/integration: experimental PFP ABI/tagging. Risks/study notes: demonstrates that bytewise copy alone is insufficient once field protection depends on object address.

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-null-init.cpp`
Purpose: validates zero-initialization of protected pointer fields. Important symbols: `S` and `null_init`; check expects `memset` followed by storing null through `llvm.protected.field.ptr`. Dependencies/integration: experimental PFP ABI/tagging. Risks/study notes: important because naive aggregate zeroing would miss required signing metadata or deactivation access.

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-struct-gep.cpp`
Purpose: verifies PFP instrumentation when field access is expressed through normal struct GEPs. Important symbols: non-standard-layout `S`, `load_pointers`, `store_pointers`; checks pin the exact GEP then `llvm.protected.field.ptr` sequence. Dependencies/integration: experimental tagged PFP. Risks/study notes: complements the higher-level PFP tests by checking low-level address computation shape.

## `sources/llvm-project/clang/test/CodeGenCXX/placement-new-ms-__noop.cpp`
Purpose: regression for MS `__noop` extension inside placement-new argument syntax. Important symbols: `S::operator new(size_t,int)` and `main` with `new (__noop) S` variants. Dependencies/integration: x86_64 Windows MSVC, MS extensions, C++11. Risks/study notes: ensures `__noop` collapses to `0` cleanly in this syntactic position and still resolves the correct placement allocator.

## `sources/llvm-project/clang/test/CodeGenCXX/pod-member-memcpys.cpp`
Purpose: large regression suite for synthesized copy assignment/constructors choosing bulk `memcpy` for POD-like regions around non-trivial members. Important symbols: many record shapes (`Basic`, `PODMember`, `ArrayMember`, `BitfieldMember*`, `ReferenceMember`, packed/empty-field variants) and `CALL_AO`/`CALL_CC` generators; checks verify which byte ranges are memcpy’d and where explicit `NonPOD` operations or volatile loads/stores remain. Dependencies/integration: C++03, Darwin/i386 targets, exceptions for ctor cleanup cases. Risks/study notes: this is ABI- and optimization-sensitive; it effectively documents Clang’s “trivial subobject chunking” algorithm.

## `sources/llvm-project/clang/test/CodeGenCXX/pointers-to-data-members.cpp`
Purpose: comprehensive ABI test for data-member pointer representation, initialization, casts, comparisons, globals, virtual bases, unions, flexible array members, and pointer arithmetic idioms. Important symbols: base structs `A/B/C`, namespaces `ZeroInit`, `Casts`, `Comparisons`, `VirtualBases`, `ContainerOf`, and numerous PR regressions; checks revolve around `-1` null representation, offset adjustment, and avoiding unnecessary memcpy. Dependencies/integration: Itanium ABI, optional new constant interpreter. Risks/study notes: key study file for Clang’s pointer-to-data-member ABI model.

## `sources/llvm-project/clang/test/CodeGenCXX/poly-unsigned.cpp`
Purpose: checks sign/zero extension behavior when converting NEON polynomial scalar types across ARM ABIs. Important symbols: `test_poly8(poly8_t) -> poly16_t`; AArch64 expects zero-extension, 32-bit ARM expects sign-extension due to ABI history. Dependencies/integration: `<arm_neon.h>`, target-feature/CPU selection, registered ARM targets. Risks/study notes: small but ABI-critical; comments explain the historical inconsistency.

## `sources/llvm-project/clang/test/CodeGenCXX/powerpc-byval.cpp`
Purpose: verifies by-value passing of non-trivial C++ objects on 32-bit PowerPC lowers to plain pointer parameters in IR. Important symbols: `S` and `byval(S,S)` with assignment inside. Dependencies/integration: PowerPC Linux target only. Risks/study notes: this is about ABI lowering shape, not object semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/ppc-mangle-mma-types.cpp`
Purpose: ensures Itanium mangling for PowerPC MMA/vector builtins is stable across CPUs. Important symbols: functions `f`, `f0`-`f3` using `__dmr2048`, `__dmr1024`, `__vector_quad`, `__vector_pair`. Dependencies/integration: multiple PowerPC64LE CPUs, no special IR content beyond symbol names. Risks/study notes: mangling stability matters for overload resolution and cross-TU linkage.

## `sources/llvm-project/clang/test/CodeGenCXX/ppc32-varargs-method.cpp`
Purpose: regression for extracting pointer-to-member-function values from `va_list` on PPC32 OpenBSD. Important symbols: forward-declared `something`, typedef `method`, and `test(va_list)`. Dependencies/integration: `<stdarg.h>` and PPC varargs ABI details around GPR usage. Risks/study notes: checks the register-save-area path; easy place for target-specific lowering bugs.

## `sources/llvm-project/clang/test/CodeGenCXX/pr11797.cpp`
Purpose: confirms default visibility scopes still permit emission of a normal function definition under hidden default visibility. Important symbols: namespace `std` visibility attribute, `#pragma GCC visibility push/pop`, and `foo`. Dependencies/integration: hidden default visibility on Itanium ABI triple. Risks/study notes: tiny linkage/visibility regression only.

## `sources/llvm-project/clang/test/CodeGenCXX/pr12104.cpp`
Purpose: ensures explicit template instantiation causes emission/reference of a static data member. Important symbols: `template struct Patch<1>;` and expected symbol `_ZN5PatchILi1EE11no_neighborE`. Dependencies/integration: relies on included/PCH-loaded header. Risks/study notes: this file is just the driver; most semantics live in `pr12104.h`.

## `sources/llvm-project/clang/test/CodeGenCXX/pr12104.h`
Purpose: defines the template static data-member case used by `pr12104.cpp`. Important symbols: `Patch<dimm>::no_neighbor`, its out-of-class definition, `f`, and `g` which ODR-uses `Patch<1>::no_neighbor`. Dependencies/integration: header is used both via textual include and PCH. Risks/study notes: good minimal example of static template member emission rules.

## `sources/llvm-project/clang/test/CodeGenCXX/pr12251.cpp`
Purpose: checks `!range` and `!noundef` metadata generation for loads of `bool` and enums under `-fstrict-enums`. Important symbols: `f(bool*)`, enums `e1`-`e16`, and metadata nodes like `[[RANGE_i32_*]]`; strict-enums off should suppress later enum ranges. Dependencies/integration: optimized i386 CodeGen with/without `-fstrict-enums`. Risks/study notes: metadata correctness affects optimizer assumptions, so wrong ranges can become miscompiles.

## `sources/llvm-project/clang/test/CodeGenCXX/pr13396.cpp`
Purpose: ensures `regparm(3)` propagates to constructors, destructors, and template constructor instantiations on i686. Important symbols: `foo`, its templated ctor, and `dummy()` forcing `foo(int)` instantiation. Dependencies/integration: i686 Linux and Itanium ctor/dtor alias pairs (`C1/C2`, `D1/D2`). Risks/study notes: calling-convention mismatches here would break linkage and runtime calls.

## `sources/llvm-project/clang/test/CodeGenCXX/pr15753.cpp`
Purpose: regression that a templated function and its explicit specialization are not spuriously emitted when unused. Important symbols: `Foo<T>` and `Foo<int>`. Dependencies/integration: `CHECK-NOT: define` only. Risks/study notes: purely about emission policy / dead template materialization.

## `sources/llvm-project/clang/test/CodeGenCXX/pr18635.cpp`
Purpose: tests TLS wrapper emission for a `thread_local` class template instance with constexpr constructor. Important symbols: `unique_ptr<T>`, `thread_local unique_ptr<int> x`, and `main`; checks require TLS global plus wrapper `_ZTW1x` calling `llvm.threadlocal.address`. Dependencies/integration: x86_64 ELF TLS lowering. Risks/study notes: wrapper emission is ABI-visible and easy to regress for templated globals.

## `sources/llvm-project/clang/test/CodeGenCXX/pr18661.cpp`
Purpose: verifies Clang still emits a function definition even when MS compatibility mode downgrades an exception-spec mismatch to a warning. Important symbols: `extern "C" void f();` then `void f() throw() {}` inside `extern "C"`. Dependencies/integration: Itanium ABI triple, MS compatibility, C++ exceptions. Risks/study notes: narrow front-end/CodeGen handoff regression; the key is “warn but emit.”
