## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-vtable-virtual-inheritance-thunk.cpp`
Exercises C++ CodeGen for pointer-authenticated vtables, VTTs, construction vtables, RTTI, and virtual-inheritance thunks on `arm64-apple-ios` and `aarch64-linux-gnu` with `-fptrauth-intrinsics`, `-fptrauth-calls`, and vtable pointer type discrimination. Important symbols are the signed `_ZTV*`, `_ZTT*`, `_ZTC*`, RTTI globals, and thunk entrypoints like `_ZTv0_n48_*`; the file’s role is ABI regression coverage for ptrauth discriminator selection and thunk authentication, with risk concentrated in target-specific offsets, Darwin/ELF linkage differences, and destructor thunk variants carrying different authenticated constants.

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth.cpp`
Minimal ptrauth-calls test: `g()` calls through a function reference and `std::terminate` is checked for the `"ptrauth-calls"` function attribute. It depends on `-fptrauth-calls` lowering call sites and runtime-ish declarations, and its study value is showing that ordinary indirect calls and synthesized termination support both inherit ptrauth call metadata.

## `sources/llvm-project/clang/test/CodeGenCXX/redefine_extname.cpp`
Validates `#pragma redefine_extname` on Solaris-style C symbols, including a deferred rename case and the rule that the pragma must not affect C++ functions. Key points are `statvfs64`→`statvfs`, `foo`→`bar`, a same-named local variable, and the explicit negative check for `foo_cpp`; risk is name-resolution confusion when structs, locals, and pragmas share identifiers.

## `sources/llvm-project/clang/test/CodeGenCXX/reference-bind-default-argument.cpp`
Tiny semantic/codegen sanity test that a default argument `B()` can bind to `const A&` through inheritance with no diagnostics. Its integration role is guarding reference-binding rules for temporary-derived-to-base conversion without relying on any runtime behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/reference-cast.cpp`
Broad regression suite for lvalue reference casts that materialize temporaries: integral, floating, bool, pointer-to-member, complex, and PR-specific cases such as `pr10592` and `PR10650`. It depends on precise temporary allocation/stores in LLVM IR and is important because many paths are easy to constant-fold or type-lower incorrectly, especially when the reference target type differs from the source expression type.

## `sources/llvm-project/clang/test/CodeGenCXX/reference-in-block-args.cpp`
Checks C++ references passed through Apple blocks, including nested block capture of `ST&` and use inside another block. The integration target is mixed C++/Blocks lowering; risk is incorrect capture mode or lifetime handling for referenced locals across nested closures.

## `sources/llvm-project/clang/test/CodeGenCXX/reference-in-blocks.cpp`
Another Blocks/C++ interop regression, this time with `__block A& tlc = *this` and a block parameter of type `range<int>&`. The file exists because earlier codegen crashed; study notes are the interaction between reference-qualified block captures, templates, and member calls through a captured reference.

## `sources/llvm-project/clang/test/CodeGenCXX/reference-init.cpp`
Covers several reference-initialization corner cases: list-initialized static reference storage, implicit construction from `params[0]`, array-reference template deduction, bit-field binding via temporary, and the C++98 vs C++11 change for `SelfReference`. It integrates semantic rules with emitted globals and copy behavior, with risk centered on version-dependent initialization and hidden temporaries.

## `sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-ms.cpp`
MS ABI test that an exported reference variable (`Exported`) does not force the backing lifetime-extended temporary to be `dllexport`. The important symbols are the reference global and its synthesized `?$RT1@...` temporary; this guards storage-class propagation bugs.

## `sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-mutable.cpp`
Checks that lifetime-extended temporaries with mutable state are emitted as `internal global`, never `internal constant`, even when bound through `const` references. Key cases are `WithMutable` and binding directly to a mutable member; risk is readonly placement of writable backing storage.

## `sources/llvm-project/clang/test/CodeGenCXX/reference-temporary-subobject.cpp`
Similar storage-class test for references bound to subobjects or bases of temporaries: the backing store is the whole object, so it must stay writable and typed as the object, not the reference type. It also explicitly guards the C++98 `skipRValueSubobjectAdjustments` path and the experimental constant interpreter, so the study focus is how CodeGen picks the materialized storage type.

## `sources/llvm-project/clang/test/CodeGenCXX/references.cpp`
Large omnibus test for reference loads, temporary binding, lifetime extension, destructor sequencing, default-argument references, bit-fields, subobject binding, globals, and local static references. Important namespaces are `N1`–`N6` plus multiple PR regressions; integration-wise this is a dense smoke test for everyday reference CodeGen, and the main risk is subtle lifetime/destruction ordering rather than syntax.

## `sources/llvm-project/clang/test/CodeGenCXX/reflection-mangle-itanium.cpp`
Negative test for C++26 reflection under the Itanium ABI: `^^int` currently must fail with `cannot compile this scalar expression yet`. Its role is simply to pin current unsupported behavior so future implementation changes are explicit.

## `sources/llvm-project/clang/test/CodeGenCXX/reflection-mangle-ms.cpp`
MSVC-ABI counterpart to the previous file, with the same `^^int` failure expectation. It ensures unsupported reflection expressions fail consistently across mangling/ABI paths.

## `sources/llvm-project/clang/test/CodeGenCXX/regcall.cpp`
Comprehensive `__regcall` test across Linux and Windows 32/64-bit targets, covering mangling, call sites, aggregate lowering, member functions, operators, constructors/destructors, templates, user-defined literals, and complex return/argument cases. The important integration point is target ABI lowering plus symbol naming, and the main risk is that Windows and non-Windows intentionally diverge for ctors/dtors and aggregate passing rules.

## `sources/llvm-project/clang/test/CodeGenCXX/regcall4.cpp`
Same coverage shape as `regcall.cpp`, but for the `-regcall4` mode and `__regcall4__` mangling flavor. Study this beside `regcall.cpp` to isolate what changes are convention-version-specific versus ordinary ABI behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/regparm.cpp`
i386-focused test for `regparm(N)` on references and by-value aggregates. It checks whether small POD-like structs are coerced into `inreg` scalars while non-trivial or empty-ish aggregates are passed indirectly, making it a compact ABI-lowering reference.

## `sources/llvm-project/clang/test/CodeGenCXX/reinterpret-cast.cpp`
Straightforward C++11 test of `reinterpret_cast` between integers, pointers, `nullptr`, and lvalue references (`void*&` to `int*&`). Its role is basic CodeGen coverage for cast forms that should mostly lower to pointer/int reinterpretation without extra semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/return.cpp`
Checks how missing returns lower under default strict-return versus `-fno-strict-return`, including plain scalars, enums, trivial/non-trivial records, and lambdas. The key integration point is whether CodeGen emits `llvm.trap`/`unreachable` or an undefined/trivial return value, with destructor-bearing returns intentionally still using strict UB optimization.

## `sources/llvm-project/clang/test/CodeGenCXX/riscv-mangle-rvv-fixed-vectors.cpp`
Very large mangling test for fixed-length RVV vector typedefs created with `riscv_rvv_vector_bits(__riscv_v_fixed_vlen * scale)` across many LMUL/element-type combinations and multiple `mvscale` settings. The important symbols are the mangled template instantiations `S<fixed_*_t>`; this file’s role is ABI naming stability, with risk concentrated in encoded VLEN math.

## `sources/llvm-project/clang/test/CodeGenCXX/riscv-mangle-rvv-vectors.cpp`
Tests direct mangling of scalable RVV builtin vector and mask types, including fp8, fp16, bfloat16, integer, unsigned, and bool forms. It has no runtime behavior; its integration role is pure frontend ABI naming for builtin vector spellings.

## `sources/llvm-project/clang/test/CodeGenCXX/riscv-rvv-fixedtypeinfo.cpp`
RTTI/typeinfo coverage for fixed-length RVV vector types, checking that each emits a `__fundamental_type_info`-based descriptor with the expected mangled type string across different fixed VLENs. It depends on the same fixed-vector typedef machinery as the mangling test, but validates typeid emission rather than function names.

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-fundamental.cpp`
Ensures Darwin emits RTTI descriptors for fundamental types and related pointer/const-pointer forms, with visibility tracked under default and hidden compilation. The important globals are `_ZTI*` and `_ZTIP*`; this is foundational ABI coverage for `typeid` on builtins.

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-hidden.cpp`
Small visibility regression ensuring a hidden derived class does not make the ABI support vtable `_ZTVN10__cxxabiv120__si_class_type_infoE` hidden. It guards against over-propagating user type visibility onto runtime support symbols.

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-layout.cpp`
Runtime-style validation of Itanium RTTI object layout by casting `type_info` to ABI structs and checking vtable kinds, base counts, base offsets/flags, incomplete-type flags, and pointee qualifier stripping through arrays. It depends on exact ABI struct layout and is a high-value study file for how class, SI, VMI, pointer, and member-pointer RTTI are physically represented.

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-linkage.cpp`
Matrix test for RTTI linkage and visibility: incomplete types, anonymous namespaces, arrays, templates, local classes in inline/non-inline functions, key functions, and function types. The important study point is that ownership of RTTI symbols follows ODR/key-function and visibility rules, not just the surface `typeid` expression.

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-mingw64.cpp`
MinGW/Cygwin-specific RTTI test, especially for virtual inheritance metadata on `_ZTI1B`, where the base offset/flags field must be `i64`. This is narrow but ABI-critical because a wrong field width silently breaks cross-toolchain compatibility.

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-qualfn.cpp`
C++17 RTTI test for `noexcept`-qualified function pointer and member-pointer types, then throwing those values to ensure the correct typeinfo descriptors are used by exception lowering. Key symbols are `_ZTIPDoFvvE` and `_ZTIM1ADoFvvE`; study focus is how `noexcept` becomes a pointer-type-info flag.

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-visibility.cpp`
Checks that class visibility propagates to RTTI: hidden types yield hidden `_ZTI*`/`_ZTS*`, while ordinary weak types remain `linkonce_odr` without hidden visibility. It is a concise policy test for user visibility annotations affecting emitted type metadata.

## `sources/llvm-project/clang/test/CodeGenCXX/runtime-dllstorage.cpp`
Extensive Windows runtime declaration/linkage test across MSVC, Itanium-on-Windows, GNU/Cygwin, dynamic vs static public std visibility, and optional explicit import/export declarations. Important dependencies are `__cxa_*`, `std::terminate`, TLS init, `atexit`, and new; the risk is combinatorial target/flag divergence, so this file is best read as a runtime symbol linkage matrix.

## `sources/llvm-project/clang/test/CodeGenCXX/runtimecc.cpp`
Ensures compiler-synthesized runtime calls on `armv7-apple-darwin` use the ABI-selected calling convention and expected attributes (`nounwind`, `noreturn`). It covers global destruction registration, exception allocation/throw, and global init wrapper emission, making it a concise study case for runtime call synthesis rather than user-authored calls.

## `sources/llvm-project/clang/test/CodeGenCXX/rvalue-references.cpp`
Exercises rvalue-reference CodeGen for base-subobject casts, lvalue/xvalue/prvalue `int&&` returns, move construction, copy elision, and member initialization from a moved scalar. The key symbols are `getA`, `f0`/`f1`/`f2`, `test_move_return`, and `test1::B::B`; risk centers on materialized temporaries and whether moves vs direct construction happen on the correct path.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-bit-field.cpp`
MSan use-after-dtor test for bit-field-heavy layouts, confirming `__sanitizer_dtor_callback_fields` uses the correct poisoned byte count and debug line mapping. The interesting study cases are forced alignment gaps, empty bit-field-only structs, and adjacent ordinary subobjects around bit-fields.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-callback.cpp`
Baseline MSan destructor instrumentation test: D1 delegates to D2, defaulted trivial destructors may disappear, and non-trivial/defaulted cases still emit poisoning once in the real destructor. It is the simplest reference for where `__sanitizer_dtor_callback_fields` should appear.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-derived-class.cpp`
Checks poisoning order for classes with virtual destructors: member fields are poisoned in `D2`, bases are destroyed, then the vptr is poisoned in the complete object path. It is useful for understanding the split among `D0`/`D1`/`D2` and where MSan hooks belong.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-fn-attribute.cpp`
Verifies `__attribute__((no_sanitize_memory))` on a destructor suppresses dtor instrumentation for that destructor, while unaffected member/template destructors still instrument normally. The integration lesson is that suppression is per-function, not contagious to callees.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-nontrivial-virtual-base.cpp`
More complex MSan ordering test with a non-trivial member, non-trivial base, and virtual base. It demonstrates how field poisoning is split around member destructor calls and how vptr poisoning of the virtual base happens after its own fields are handled.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-repress-aliasing.cpp`
Ensures the derived-class vtable contains only the derived destructors, not aliased base destructors, under MSan use-after-dtor mode. Its role is to prevent aliasing from bypassing instrumentation or confusing virtual dispatch metadata.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-tail-call.cpp`
Checks that sanitized destructors carry `"disable-tail-calls"="true"` and still emit an explicit poisoning call before returning. This guards an optimization hazard where tail calls could remove or reorder the sanitizer hook.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-trivial-base.cpp`
Validates that when a base has a trivial destructor, the derived destructor directly poisons the base-class memory region after handling its own members. The study value is the direct byte-range poisoning rather than emitting a base dtor call.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-trivial.cpp`
Marked `XFAIL`; intended to test whole-object dtor poisoning for a trivial aggregate. Its main note is not the current behavior, but that this scenario is intentionally unresolved and tied to the referenced sanitizer issue.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-vtable.cpp`
MSan regression for vptr poisoning with virtual inheritance: `BD1` destroys `B`, then virtual base `A`, then poisons the vptr; `AD2` poisons fields and its own vptr. This file is a compact reference for where vptr poisoning occurs relative to virtual base teardown.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-zero-size-field.cpp`
Detailed C++20 layout test for `[[no_unique_address]]` empty and non-trivial empty members mixed with trivial/non-trivial fields, checking how destructor poisoning ranges split around zero-size subobjects and destructor calls. The risk is subtle layout-dependent off-by-one or overlapping-range logic, so this is the most layout-sensitive MSan file in the set.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-no-dtor-callback.cpp`
Negative counterpart to the sanitizer dtor tests: with `-fno-sanitize-memory-use-after-dtor`, destructors should still exist but contain no sanitizer callback insertion. Its role is policy enforcement for the opt-out flag.

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-trap-loop.cpp`
Checks that sanitizer trap mode with `-fsanitize-trap-loop` lowers failure edges to `llvm.looptrap()` rather than ordinary trap emission, both for CFI vcall and signed overflow. It integrates sanitizer lowering with LLVM IR control-flow shape.

## `sources/llvm-project/clang/test/CodeGenCXX/scoped-enums.cpp`
Small test for C++11 scoped enums (`enum class` and `enum struct`) plus signed comparison behavior for an explicitly `int`-based enum. The key check is that `PR17103` compares with signed `<`, not unsigned.

## `sources/llvm-project/clang/test/CodeGenCXX/sections.cpp`
MS extensions test for `#pragma const_seg`, `data_seg`, `bss_seg`, `code_seg`, and `#pragma section`, including stack push/pop behavior, warnings when const placement is invalid due to mutability or non-trivial special members, and `__declspec(allocate)` section semantics. This integrates source pragmas into global/function section assignment and is risky because constness, ctor/dtor triviality, and section flags all interact.

## `sources/llvm-project/clang/test/CodeGenCXX/sizeof-unwind-exception.cpp`
Exception ABI test ensuring the catch-object address is computed from `__cxa_begin_catch` with the correct platform-specific `UnwindException` size offset. The main study note is that the same source yields different GEP offsets and even calling convention differences on MinGW ARM.

## `sources/llvm-project/clang/test/CodeGenCXX/skip-vtable-pointer-initialization.cpp`
Policy test for when destructors may skip reinitializing the vptr: trivial destructor bodies and trivially-destructible fields can avoid the store, while non-trivial or unavailable field/base dtors require it; one case also checks VTT emission without vptr reinit. This is valuable for understanding Clang’s heuristic boundary between semantic necessity and optimization.

## `sources/llvm-project/clang/test/CodeGenCXX/sparcv9-abi.cpp`
Simple ABI-lowering test on SPARCv9: POD `pod` is passed in an `i64` aggregate form, while non-POD `notpod` is passed indirectly by pointer. It isolates the classic ABI distinction between trivial and non-trivial records.

## `sources/llvm-project/clang/test/CodeGenCXX/specialized-static-data-mem-init.cpp`
Checks that a template static data member with dynamic initialization emits both the object and its guard variable for a specialization like `C<int>::needs_guard`. It integrates template instantiation with guarded static initialization support.

## `sources/llvm-project/clang/test/CodeGenCXX/speculative-devirt-metadata.cpp`
Ensures speculative devirtualization mode emits `llvm.public.type.test`/`llvm.type.test` plus `llvm.assume` before virtual calls when the dynamic type is constrained enough. Key actors are `A`, `B`, internal `D`, and calls `af`, `dg1`, `df1`, `dh1`; the risk is missing or overly-public metadata on hidden/internal types.

## `sources/llvm-project/clang/test/CodeGenCXX/speculative-vtt.cpp`
Regression test that constructing `new D` in a diamond-like template/virtual-base hierarchy does not force emission of unavailable or unwanted references to `B<int>::~B()` or construction vtables/VTT fragments. It guards a codegen path where speculative VTT usage could accidentally instantiate non-emitted pieces.

## `sources/llvm-project/clang/test/CodeGenCXX/spirv-amdgcn-float16.cpp`
Checks `spirv64-amd-amdhsa` lowering of `_Float16` arithmetic to ordinary `half` loads, ops, and stores, with allocas in the default alloca address space and explicit `addrspacecast` to SPIR-V generic-looking `addrspace(4)`. It is a compact backend-facing ABI/addrspace sanity test.

## `sources/llvm-project/clang/test/CodeGenCXX/split-stacks.cpp`
Tests propagation of the `"split-stack"` function attribute under `-fsplit-stack`, and suppression via `[[gnu::no_split_stack]]` on ordinary and templated functions. Its integration role is purely attribute emission and inheritance across instantiations.

## `sources/llvm-project/clang/test/CodeGenCXX/sret_cast_with_nonzero_alloca_as.cpp`
AMDGPU ABI test for an `sret` result in nonzero alloca address space (`addrspace(5)`), verifying Clang inserts the necessary `addrspacecast` before byte-wise writes into the returned aggregate. The risk is mishandling mixed address spaces when doing manual `char*`/`reinterpret_cast<char*>` stores into the sret object.
