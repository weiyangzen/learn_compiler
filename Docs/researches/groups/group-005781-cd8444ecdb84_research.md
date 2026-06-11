## `sources/llvm-project/clang/test/CodeGenCXX/auto-var-init.cpp`
Large CodeGen regression test for `-ftrivial-auto-var-init={pattern,zero}` across scalars, aggregates, atomics, vectors, unions, inheritance, padding, and special cases under `-O0/-O1` and `x86_64/i386`. Key machinery is `TEST_UNINIT/TEST_BRACES/TEST_CUSTOM`, `used(T&)`, architecture-dependent `inits[]`, and pervasive `FileCheck` prefixes validating concrete IR stores, `memcpy/memset`, synthesized `@__const.*` globals, and `!annotation !{!"auto-init"}`. Integration role is to pin Clang’s auto-init lowering policy and optimization behavior; visible risks are optimizer-caused metadata loss called out by `FIXME`, tail-padding/vector TODOs, and heavy dependence on target ABI/layout details.

## `sources/llvm-project/clang/test/CodeGenCXX/auto-variable-template.cpp`
Exercises codegen for C++14 variable templates, both namespace-scope (`vtemplate<int>`) and member variable templates (`pack<char>::some_boolean_cx_value<int>`). Important symbols are `struct f`, template variable `vtemplate`, and `pack<T>::some_boolean_cx_value`; checks assert `linkonce_odr` emission of the instantiated global and direct calls/returns from `main`, `usage`, and `otherusage`. This integrates with Clang template instantiation and ODR linkage rules; study note is that member variable templates are tested through both type and object access to ensure identical constant codegen.

## `sources/llvm-project/clang/test/CodeGenCXX/bad-codegen-for-constexpr-structured-bindings.cpp`
Regression test for constexpr structured binding lowering in C++26 tuple-like decomposition. It defines a minimal tuple protocol via `std::tuple_size`, `std::tuple_element`, and friend `get` on `Range<N>`, then checks that `static constexpr auto [I] = Range<1>()` becomes an internal constant `i8 0` and `f()` returns its address. Integration point is constant evaluation plus structured-binding storage creation; risk area is subtle interaction between tuple customization and static storage duration.

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield-access-empty.cpp`
Layout-only test for whether bitfield storage can be merged across empty members, especially `[[no_unique_address]] Empty`. The important configs are a wide target matrix split by cheap/expensive unaligned access and endianness, with `-fdump-record-layouts-simple` checked for LLVM type shape and `CGBitFieldInfo` storage offsets in `P1`–`P7`. It guards ABI-sensitive record layout decisions; study note is the contrast between `[[no_unique_address]] Empty` and ordinary `Empty e`, plus special handling of zero-width bitfields and non-trivial destructors.

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield-access-tail.cpp`
Companion layout test for when Clang may reuse tail padding for bitfield storage. Structures compare POD/non-POD, packed/non-packed, and virtual-base cases (`Pod`, `PPod`, `NonPod`, `D`, `E`) under many triples, with checks focused on LLVM type packing and `CGBitFieldInfo` storage size/offset expansion from 24 to 32 bits. Integration role is record-layout/codegen policy around tail padding legality; risks are ABI drift across targets and the non-POD/virtual inheritance cases where reuse must be conservative.

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield-ir.cpp`
IR-level optimization test showing how incrementing bitfields is lowered depending on layout. `Tail` and `Char` allow narrow loads/stores (`i16`/`i8`) while `Int` uses masked `i32` read-modify-write sequences because a full storage unit is shared with a following `int`. This file ties record layout to concrete optimized IR patterns; study note is that destructor presence in `Tail` affects layout policy but not these specific access sequences.

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield-layout.cpp`
Mixes layout checks and executable semantics for unusual bitfield widths in unions/locals, including over-wide fields (`int b:39`, `unsigned long long b:65`) and signed truncation behavior. Important symbols are `Test1`–`Test4`, `test_assign`, `test_init`, and the `extern "C"` truncation tests that ensure constant folding returns expected signed values like `-1` or `3917`. Integration role is ABI/layout plus semantic truncation of bitfield initialization/reads; risk area is target-width sensitivity, especially LP64-specific union layouts.

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield.cpp`
Comprehensive bitfield codegen test spanning endianness, padding widening, zero-width separators, unions, virtual bases, and C++ memory-model constraints. Namespaces `N0`–`N7` isolate scenarios, and checks validate both dumped `CGBitFieldInfo` and generated IR masks/shifts/load widths on x86_64 vs PPC64. This is central regression coverage for Clang’s bitfield access strategy; the main study notes are where widening is allowed (`N2`, `N3`, `N5`) versus forbidden (`N1`, `N4`, `N6`, `N7`) due to adjacent storage, inheritance, or zero-length bitfield partitions.

## `sources/llvm-project/clang/test/CodeGenCXX/block-byref-cxx-objc.cpp`
Tests C++ object semantics for `__block` captures with Objective-C blocks and exceptions enabled. `A` has a potentially throwing destructor, `B` a normal destructor; checks verify generated byref copy/dispose helpers call copy ctors/dtors and that block copy/destroy helper signatures and unwind behavior differ accordingly, while `test1::test` confirms unreachable `__block` variables do not force emission. Integration point is Blocks runtime helper synthesis plus EH cleanup; risk area is exception-safe disposal ordering.

## `sources/llvm-project/clang/test/CodeGenCXX/block-byref.cpp`
Minimal regression that a C++ reference captured by a block still mutates the original global. `test()` binds `int &a = b` and creates a block assigning `2`; checks only require the block invoke function to store into `@b`. Its role is ensuring reference capture lowering aliases the referent, not a copied temporary; low complexity but ABI-sensitive to block capture layout.

## `sources/llvm-project/clang/test/CodeGenCXX/block-capture.cpp`
Regression test for interaction between a lambda-produced initializer and a later block capture of a `__block` variable. The important symbol is synthesized `%struct.__block_byref_baz`; checks confirm forwarding-pointer setup and final `_Block_object_dispose` call. Integration role is byref storage lifetime management in mixed lambda/block code; study note is that the lambda is only used to initialize `baz`, not to test lambda capture semantics directly.

## `sources/llvm-project/clang/test/CodeGenCXX/block-destruct.cpp`
Very small test ensuring a `__block` object with a non-trivial destructor gets destroyed. `struct A { ~A(); }` and `f()` are enough; FileCheck looks for `_ZN1AD1Ev`. This protects block/byref cleanup generation for local lifetime end.

## `sources/llvm-project/clang/test/CodeGenCXX/block-in-ctor-dtor.cpp`
Checks that multiple block literals created inside constructors and destructors get unique internal invoke functions, including within a class with virtual inheritance. Important symbols are `Zone::Zone`, `Zone::~Zone`, `X::X`, and `X::~X`; checks assert distinct `block_invoke` names for each literal site. Integration role is name mangling and emission stability for blocks in special member functions; risk is symbol collision across ctor/dtor variants.

## `sources/llvm-project/clang/test/CodeGenCXX/block-inalloca.cpp`
Windows/MSVC-specific block ABI regression for by-value parameter passing with `inalloca`. `struct S` has a copy ctor and global block `void (^b)(S) = ^(S) {};`; the check validates descriptor access through a packed temporary layout `<{ ptr, %struct.S, [3 x i8] }>`. This ties block invocation lowering to MSVC argument ABI; study note is the test is narrowly about descriptor placement, not helper generation.

## `sources/llvm-project/clang/test/CodeGenCXX/block.cpp`
Crash-only smoke test for blocks capturing a `__block` C++ object under both Itanium and MS ABI. `Test` has virtual and copy behavior, `main` captures `t` and calls `t.use()` inside a block, but there are no semantic checks beyond successful emission. Integration role is broad stability coverage for block capture of non-trivial C++ types.

## `sources/llvm-project/clang/test/CodeGenCXX/blocks-cxx11.cpp`
Tests constant folding and capture semantics for C++11 blocks with const scalars, references, complex numbers, and a nested block inside a lambda capturing a non-POD `A`. Key functions are `takeItByValue`, `takeABlock`, and `test_block_in_lambda::test`; checks show when literals fold to immediate values versus loads, and when block captures require copy-ctor/destructor calls. This integrates constant-expression handling with block capture codegen; notable risk is missed foldability for const references, explicitly marked by TODO comments.

## `sources/llvm-project/clang/test/CodeGenCXX/blocks.cpp`
Broad C++ block codegen regression suite covering nested blocks, capture elision for `const` objects, mutable/non-trivial captures, `__block` copy/dispose helpers, temporary lifetime in block bodies, conditional block creation with cleanups, `this` capture in templates, volatile copy constructors, and internal linkage for helper symbols. Namespaces `test0`–`test10` and the anonymous namespace isolate cases; checks focus on emitted helper names, constructor/destructor calls, control-flow cleanup state, and block descriptor linkage. This is a central integration test for Blocks runtime lowering in C++; risk areas are helper registration, cleanup ownership, and linkage/mangling of synthesized functions.

## `sources/llvm-project/clang/test/CodeGenCXX/bool-bitfield.cpp`
Regression test for a past crash when assigning to a `bool : 1` bitfield inside an `if` condition. `func1` should lower to normal boolean control flow, and the check only requires a branch and return in emitted IR. It protects a narrow but common bool-bitfield assignment path.

## `sources/llvm-project/clang/test/CodeGenCXX/bpf-debug-info-alias.cpp`
Debug-info test for aliases on the BPF target. It defines function alias `__cat_op0` to `e` and variable alias `alias_var` to `global_var`, then checks both LLVM aliases and matching `DIImportedEntity` metadata referring back to the aliased subprogram/global. Integration role is DWARF/debug metadata correctness for alias declarations; risk is divergence between IR aliasing and debug entity ownership.

## `sources/llvm-project/clang/test/CodeGenCXX/bug135668.cpp`
Exception-path regression for `new TestClass()` where `operator delete` is private but `Foo` is declared as a friend of `TestClass`. `Foo::test_method` is checked to call custom `operator new`, invoke the constructor, access `field`, and call private `operator delete` on the EH unwind path. Integration point is access control during synthesized cleanup emission; risk is mishandling friendship for implicitly generated delete calls.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-amdgcn-atomic-inc-dec.cpp`
Extensive HIP/device CodeGen test for `__builtin_amdgcn_atomic_inc{32,64}` and `dec{32,64}` across plain/volatile pointers, shared/global/constant address spaces, and multiple memory orders and scopes. Checks compare `amdgcn-amd-amdhsa` vs `spirv64-amd-amdhsa`, validating `atomicrmw uinc_wrap/udec_wrap`, syncscope mapping (`workgroup/agent/wavefront` vs `workgroup/device/subgroup`), address-space casts, volatile propagation, and `!amdgpu.no.fine.grained.memory` metadata. This is ABI/binary-tooling relevant because it pins target-specific IR contracts for AMDGPU and SPIR-V backends; study note is that even constant address space is treated via explicit addrspacecasts rather than special intrinsics.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-amdgcn-fence.cpp`
Tests `__builtin_amdgcn_fence` lowering for scope strings and memory-region qualifiers. `test_memory_fence_success`, `test_local/global/image`, and `test_mixed` check plain `fence` instructions, target-dependent syncscope remapping for SPIR-V, and `!mmra` metadata encodings like `!"amdgpu-synchronize-as", !"local"` and combined region lists. Integration role is fence builtin contract between Clang frontend and AMDGPU/SPIR-V backends; risk is metadata ordering/deduplication and scope-name translation.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-atomic-compare_exchange.cpp`
Regression test for `__c11_atomic_compare_exchange_strong` on small aggregate atomics with awkward sizes `S<3>`, `S<4>`, and `S<6>`. The generated IR shows when Clang pads into aligned temporaries (`{S,[1 x i8]}` or `{S,[2 x i8]}`), issues `cmpxchg` on widened integer types (`i32`/`i64`), and copies the old value back into `expected` on failure. This file integrates C11 atomics with C++ aggregate ABI lowering; study note is the size/alignment threshold where direct loads suffice (`S<4>`) versus staging buffers are required.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-bit-cast-no-tbaa.cpp`
Targets a specific alias-analysis property of `__builtin_bit_cast`: resulting loads should use may-alias TBAA, not source-type TBAA. `test_scalar`, `test_scalar2`, and `test_same_type` all check loads tagged with `!{!"omnipotent char", ...}`-based metadata. Integration role is optimization safety around bit reinterpretation; risk is unsound TBAA enabling miscompiles.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-bit-cast.cpp`
General CodeGen coverage for `__builtin_bit_cast` between scalars, structs, arrays, and complex types, both lvalue and rvalue. Important symbols are `two_ints`, `two_floats`, and functions like `test_aggregate_to_scalar`, `test_scalar_to_aggregate`, and `test_complex`; checks show either direct typed loads or `llvm.memcpy` into stack temporaries depending on representation. This integrates frontend semantic constraints with ABI-preserving IR generation; study note is that aggregates often return as coerced scalars/vectors in IR rather than literal struct returns.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-calling-conv.cpp`
Verifies that builtin and standard function declarations get the correct target calling convention, independent of user default-calling-conv settings. `user()` calls `::operator new`, `__builtin_erff`, and `foo()`, and checks compare Linux, SPIR, and Win32 emission: SPIR adds `spir_func`, Windows applies `stdcall` only to user functions/operator new but not to the builtin `erff`. Integration role is ABI conformance for builtins and redeclarations; risk is accidental propagation of platform-default or user-forced calling conventions onto builtin decls.
