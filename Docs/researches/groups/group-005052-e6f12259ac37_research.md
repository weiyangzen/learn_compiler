## `sources/llvm-project/clang/test/CIR/CodeGen/aligned-allocation.cpp`
- Purpose: regression test for C++17 over-aligned `new`/`delete` in CIR and LLVM lowering.
- Key symbols: `struct alignas(32) Big { char data[80]; }`, `f()`, calls to `_ZnwmSt11align_val_t` and `_ZdlPvmSt11align_val_t`.
- Configuration: runs `clang_cc1` with `-std=c++17`, `-fclangir`, and checks both CIR and LLVM against classic LLVM codegen.
- Integration role: validates that object size is rounded to `96` and alignment `32` is threaded through allocation and sized/aligned delete.
- Risks/study notes: this is ABI-sensitive; mismatching padded size, chosen operator overload, or omission of alignment metadata would break parity with Itanium C++ runtime expectations.

## `sources/llvm-project/clang/test/CIR/CodeGen/alignment.c`
- Purpose: checks global alignment emission for explicit `aligned` attributes and default large-array alignment.
- Key symbols: `a`, union `b`, and `test5[1024]`; expected alignments are `32`, `32`, and `16`.
- Configuration: compares CIR, CIR-to-LLVM, and classic LLVM output on `x86_64-unknown-linux-gnu`.
- Integration role: exercises CIR global lowering for attributed globals and target-default alignment calculation.
- Risks/study notes: `test5` shows target ABI alignment still matters without explicit attributes; file notes missing compound literal coverage, so alignment behavior there is not validated yet.

## `sources/llvm-project/clang/test/CIR/CodeGen/alloc-size.c`
- Purpose: verifies preservation of `alloc_size` attributes on direct calls, function pointers, and typedef-based function pointer types.
- Key symbols: `my_malloc`, `my_calloc`, `malloc_function_pointer`, `calloc_function_pointer`, typedefs `my_malloc_fn_pointer_type` / `my_calloc_fn_pointer_type`, and the three caller functions.
- Configuration: checks CIR call attributes like `allocsize = array<i32: ...>` and LLVM callsite attributes like `allocsize(0,1)`.
- Integration role: ensures semantic parameter indices are rebased correctly between declaration form and callsite form, especially for indirect calls with extra leading parameters.
- Risks/study notes: index rebasing is the fragile part; direct declarations use source parameter numbering, but LLVM call attributes reflect callee parameter positions after any hidden or non-size parameters.

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-address-spaces.cpp`
- Purpose: validates AMDGPU default global/constant address-space selection in non-OpenCL/HIP C++ mode.
- Key symbols: `globalVar`, `globalArray`, `staticGlobal`, `constGlobal`, `constArray`, `getStaticGlobal()`.
- Configuration: uses `-triple amdgcn-amd-amdhsa` and prints CIR before `cir-target-lowering` to compare language AS (`offload_*`) against target AS (`1`, `4`).
- Integration role: exercises `getGlobalVarAddressSpace` and target-lowering conversion for globals with different storage/constness.
- Risks/study notes: constant promotion is observable ABI/lowering behavior here; `extern const` is used specifically to force emission and avoid optimization removing the test subject.

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-array-addrspace.cpp`
- Purpose: tests that AMDGPU address spaces survive array decay and element access.
- Key symbols: `globalArr[10]`, `takes_ptr`, `pass_global_array()`, `index_global_array(int)`.
- Configuration: compares CIR, CIR-to-LLVM, and classic LLVM for array-to-pointer decay and element GEP/load patterns on address-space-1 globals.
- Integration role: covers two critical CIR ops, `array_to_ptrdecay` and `get_element`, and the needed `address_space` cast to flat pointers for calls.
- Risks/study notes: incorrect preservation would either emit flat pointers too early or lose AS on loads; classic codegen differs slightly for indexing by addrspacecasting the base first, so CIR is asserting a more AS-preserving path.

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-call-addrspace-cast.cpp`
- Purpose: checks pointer argument lowering when passing AMDGPU global/private pointers to functions expecting flat pointers.
- Key symbols: `globalVar`, `takes_ptr`, `call_with_global_ptr()`, `call_with_local_ptr()`.
- Configuration: `amdgcn-amd-amdhsa` target, with checks for globals in AS1 and stack allocas in AS5.
- Integration role: validates explicit `cir.cast address_space` insertion for both globals and local `alloca` results before calls.
- Risks/study notes: stack allocation AS matters on AMDGPU; if CIR modeled local allocas as flat pointers, the test would miss backend-specific correctness issues.

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-stack-alloca-array-decay.cpp`
- Purpose: tests decay of a stack-allocated array in AMDGPU private memory to a generic `const char *`.
- Key symbols: `foo()`, local `fmt[] = "hello"`, `tmp`.
- Configuration: compares CIR, CIR-to-LLVM, and classic LLVM for AS5 allocas and subsequent `addrspacecast`.
- Integration role: ensures CIR handles a common local-array decay case by casting the alloca storage from private AS to flat before applying `array_to_ptrdecay`.
- Risks/study notes: this is a narrow but important case because the temporary pointer variable itself also lives in AS5; both source and destination stack slots need casting before normal C semantics resume.

## `sources/llvm-project/clang/test/CIR/CodeGen/amdgpu-target-lowering-as.cpp`
- Purpose: targeted test for `LangAddressSpaceAttr -> TargetAddressSpaceAttr` conversion in `cir-target-lowering`.
- Key symbols: globals `g_global`, `g_constant`; `func_ptr_args(...)`; `get_globals()`.
- Configuration: uses pre/post lowering IR dumps and explicitly documents AMDGPU mappings: global `1`, local `3`, constant `4`, private `5`.
- Integration role: covers three lowering surfaces called out in comments: `GlobalOp`, `FuncOp` pointer argument types, and `get_global` result pointer types.
- Risks/study notes: this file is about attribute conversion, not runtime semantics; it intentionally avoids unsupported `opencl_local/private` globals and instead exercises those spaces through parameter types.

## `sources/llvm-project/clang/test/CIR/CodeGen/annotate-attribute.c`
- Purpose: broad regression test for `__attribute__((annotate(...)))` on C globals, functions, static locals, multi-annotation cases, and annotations with arguments.
- Key symbols: `annotated_var`, `annotated_func`, `deferred_annotated`, `multi_annotated`, `annotated_with_args`, `with_static_annotated`, `uniq_a`/`uniq_b`, `inherited`.
- Configuration: Android AArch64 target; checks both CIR annotation attrs and LLVM lowering to `@llvm.global.annotations`, metadata strings, and cached args structs.
- Integration role: validates both front-end collection of annotations into `#cir.annotation<...>` and LLVM-lowering cache behavior for annotation strings/argument payloads.
- Risks/study notes: several tricky paths are explicitly covered: deferred emission, decl+def inheritance merging, arg-struct uniquing, and static-local annotation emission through a different code path than plain globals.

## `sources/llvm-project/clang/test/CIR/CodeGen/annotate-attribute.cpp`
- Purpose: ensures C++ ABI lowering accepts `cir::AnnotationAttr` on C++ entities without trying to transform it.
- Key symbols: annotated type `Tagged`, member `get`, static member `sget`, free function `use_tagged`, namespace global `ns::g`.
- Configuration: Android AArch64 target; checks CIR annotations on mangled C++ functions and global emission plus `@llvm.global.annotations`.
- Integration role: specifically covers CXX ABI lowering paths involving mangling, member functions, and namespace-scope globals.
- Risks/study notes: the comment makes the intent explicit: annotation attrs must be treated as already legal during `CXXABILowering`; missing that would fail on ordinary C++ constructs even if C tests passed.

## `sources/llvm-project/clang/test/CIR/CodeGen/arg-attrs.cpp`
- Purpose: verifies parameter and return pointer attributes such as `nonnull`, `noundef`, `align`, and `dereferenceable`.
- Key symbols: `Struct::this_func`, `Struct::arg_attr`, `Aligned32::method`, `aligned_ref`, `return_int_ref`, `return_aligned_ref`, `caller`.
- Configuration: compares CIR against both CIR-to-LLVM and classic codegen; deliberately includes an incomplete type reference and an over-aligned class.
- Integration role: tests CIR’s ability to attach ABI-relevant pointer attributes to implicit `this`, reference parameters, and reference returns.
- Risks/study notes: the `Struct s` by-value parameter exposes a divergence: CIR lowers it as a record value in its own pipeline while classic LLVM uses `byval`; that difference is intentional and worth tracking when comparing downstream ABI behavior.

## `sources/llvm-project/clang/test/CIR/CodeGen/array-ctor.cpp`
- Purpose: checks lowering of `cir.array.ctor` into explicit construction loops for arrays of class type.
- Key symbols: `struct S { S(); }`, `foo()`, `zero_sized()`, `multi_dimensional()`.
- Configuration: inspects IR before `cir-lowering-prepare` and after, plus LLVM and classic LLVM output.
- Integration role: verifies the canonical lowering shape: compute start/end pointers, keep an iterator alloca, loop with `ptr_stride`, and skip emission for zero-sized arrays.
- Risks/study notes: multi-dimensional arrays are flattened before construction; zero-length arrays are an important no-op case so constructor calls must disappear entirely.

## `sources/llvm-project/clang/test/CIR/CodeGen/array-dtor.cpp`
- Purpose: checks lowering of `cir.array.dtor` into reverse-order destruction loops.
- Key symbols: `struct S { ~S(); }`, `test_cleanup_array()`, `test_cleanup_zero_length_array()`, `multi_dimensional()`.
- Configuration: uses pre-lowering and post-lowering CIR plus LLVM/classic output.
- Integration role: mirrors constructor lowering but in reverse: initialize iterator to end, stride by `-1`, destroy previous element, and stop at the start pointer.
- Risks/study notes: reverse destruction order is semantically required for C++; the flattened multi-dimensional case confirms CIR reuses the same linearized element traversal for teardown.

## `sources/llvm-project/clang/test/CIR/CodeGen/array-init-loop-exprs.cpp`
- Purpose: exercises `ArrayInitLoopExpr` lowering inside implicit copy constructors for non-trivially copyable array members, including nested multidimensional copies.
- Key symbols: `NonTrivial`, `HasNonTrivialArray`, `HasMultiDimArray`, generated copy ctors `C1`/`C2`, `make_copy`, `make_multi_copy`.
- Configuration: compares CIR’s explicit iterator-based loops with LLVM/classic patterns; comments note ordering differences between CIR and classic codegen.
- Integration role: validates that CIR computes element indices via pointer differences and recursively lowers nested array copies into nested loops.
- Risks/study notes: this area is structurally complex and ABI-sensitive because it touches implicit special members; the nested case is the best study target for understanding how CIR models recursive array initialization.

## `sources/llvm-project/clang/test/CIR/CodeGen/array.cpp`
- Purpose: comprehensive array codegen test covering globals, local initialization, decay, indexing, multidimensional access, `_Complex`, `_BitInt` indices, huge arrays, and constant-copy optimizations.
- Key symbols: many globals (`a` through `h`, `huge`, extern `b`/`bb`) and local functions `func`..`func12`, `array_with_complex_elements`, `boolean_index_access`, `bitint_index_access`, `access_last_element_of_huge_array`.
- Configuration: validates CIR constants (`#cir.const_array`, `#cir.zero`, `#cir.const_record`), memcpy/copy lowering, and parity with classic LLVM.
- Integration role: this is a wide coverage file for array representation and access patterns, including subtle index type conversions and special element types.
- Risks/study notes: notable edge cases are boolean subscripts (`bool_to_int`), signed narrow `_BitInt` sign extension to pointer width, and extremely large constant array extents; some CIR checks appear typoed as `CIR"` in comments, which is likely harmless in FileCheck comments but worth noticing.

## `sources/llvm-project/clang/test/CIR/CodeGen/asm-label-inline-builtins.c`
- Purpose: ensures asm-renamed inline builtins keep a consistent generated `*.inline` symbol name at both definition and call sites.
- Key symbols: asm-labeled `vprintf`, `__vfprintf_chk`, `__vprintf_chk`, inline wrapper `vprintf(...)`, and `test(...)`.
- Configuration: disables LLVM passes to preserve raw naming and compares CIR, CIR-to-LLVM, and classic LLVM.
- Integration role: validates name formation for inline wrappers when declarations use GNU `__asm` labels, a pattern common in libc headers.
- Risks/study notes: symbol identity is the core risk; the callee must be emitted as `@__vprintfieee128.inline` and the caller must reference exactly that symbol rather than the source spelling.

## `sources/llvm-project/clang/test/CIR/CodeGen/asm-label-redirect-inline.c`
- Purpose: regression test for asm-redirected declarations whose later inline definition has a different prototype.
- Key symbols: `struct my_stat`, `struct my_stat64`, `xreal_impl`, inline `real_impl`, asm-redirected `my_stat`, and `test`.
- Configuration: disables LLVM passes and heavily documents CIR’s lazy `FuncOp` materialization plus later signature replacement.
- Integration role: ensures pre-existing direct calls are rewritten into indirect bitcasted calls when the canonical function signature changes after inline body emission.
- Risks/study notes: this is a subtle type-rewrite hazard. The CIR check is stricter than LLVM output because LLVM IR can still show a plain call after later normalization, while CIR must explicitly survive the prototype mismatch at rewrite time.

## `sources/llvm-project/clang/test/CIR/CodeGen/asm-label-redirect.c`
- Purpose: simulates GNU `__REDIRECT_NTH` with two declarations mapping to the same asm symbol but different pointee types.
- Key symbols: `my_stat`, `real_impl`, structs `my_stat` / `my_stat64`, `test`.
- Configuration: raw codegen with LLVM passes disabled to keep call shapes visible.
- Integration role: shows CIR collapsing both declarations to one symbol, using a direct call when operand types match the stored signature and an indirect bitcast call when they do not.
- Risks/study notes: first-seen declaration order determines the stored CIR function type; downstream behavior therefore depends on materialization order, which is exactly what this regression guards.

## `sources/llvm-project/clang/test/CIR/CodeGen/assign-operator.cpp`
- Purpose: covers ordinary overloaded assignment, assignment expression result semantics, implicit copy assignment generation, trivial-member memcpy selection, and operand evaluation order.
- Key symbols: `x::operator=(int)`, `f(int,int)`, structs `A/B/C`, generated `C::operator=`, `copy_c`, structs `D/E`, `copy_ref_to_ref`.
- Configuration: Android AArch64 C++11 target; compares CIR, CIR-to-LLVM, and classic LLVM.
- Integration role: validates multiple assignment lowering paths: explicit member operator calls, builtin compound assignment, synthesized special members, and sequencing of RHS-before-LHS for reference-returning expressions.
- Risks/study notes: the `C` case is the most ABI-relevant: non-trivially-copyable `B` still uses bulk copy for the array member because assignment is trivial/defaulted there; `copy_ref_to_ref` guards against evaluation-order regressions.

## `sources/llvm-project/clang/test/CIR/CodeGen/assume-attr.cpp`
- Purpose: tests lowering of C++23-style `[[assume(... )]]` into `cir.assume` / `llvm.assume` only for side-effect-free predicates.
- Key symbols: `hasSideEffect()`, `globalVar`, `assume1/2/3`, and `usage(int,int)`.
- Configuration: compares CIR, CIR-to-LLVM, and classic LLVM for constant/global/local operands and short-circuit boolean lowering.
- Integration role: checks that assumptions are emitted after evaluating the predicate and that logical `&&` becomes control-flow plus phi/ternary reconstruction.
- Risks/study notes: side-effect filtering is essential; `[[assume(hasSideEffect())]]` must not generate an assume. CIR and classic LLVM also differ in constant folding aggressiveness (`globalVar` / `local`), which the checks intentionally allow.

## `sources/llvm-project/clang/test/CIR/CodeGen/atomic-scoped.c`
- Purpose: extensive test of scoped atomic builtins and syncscope lowering, including dynamic memory-scope selection.
- Key symbols: wrappers around `__scoped_atomic_*` intrinsics for load/store/xchg/cmpxchg/fetch ops and `dynamic_sync_scope`.
- Configuration: inspects CIR before `cir-target-lowering`, after lowering, plus LLVM/classic output. On x86_64, non-system scopes collapse to `system`.
- Integration role: validates two stages: front-end CIR captures source scopes like `single_thread`, `device`, `workgroup`, etc.; target lowering canonicalizes unsupported scopes for the target.
- Risks/study notes: the file is intentionally repetitive because each builtin shape has slightly different result/ordering semantics. `dynamic_sync_scope` is the most informative case for study because it shows switch-based expansion over runtime scope values.

## `sources/llvm-project/clang/test/CIR/CodeGen/atomic-thread-fence.c`
- Purpose: verifies thread-fence and signal-fence lowering for constant and variable memory orders, plus interaction with nearby atomic loads/stores.
- Key symbols: `applyThreadFence`, `applySignalFence`, `modifyWith*Fence`, `loadWith*Fence`, `const_*fence`, `variable_*fences`, and `struct Data`.
- Configuration: CIR is checked on AArch64 for fence ops; LLVM/classic LLVM are checked on x86_64 for resulting `fence` instructions and control-flow expansion.
- Integration role: covers both fixed-order mapping (`consume` treated as `acquire`, `relaxed` omitted) and runtime-order lowering into `switch` blocks that conditionally emit fences.
- Risks/study notes: distinction between `syncscope(system)` and `syncscope(single_thread)` is the core semantic axis. The variable-order cases are useful to study because CIR emits explicit `cir.switch` and classic LLVM uses slightly different CFG shapes while preserving the same order-to-fence mapping.
