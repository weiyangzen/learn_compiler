## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-aligned-alloc.cpp`
- Purpose: exercises coroutine allocation/deallocation selection when `-fcoro-aligned-allocation` is enabled.
- Key items: `task`..`task8` promise types vary `operator new/delete` overload sets, `get_return_object_on_allocation_failure`, and aligned forms using `std::align_val_t`; checks target `llvm.coro.size`, `llvm.coro.align`, `_Znwm...align_val_t...`, and matching deletes.
- Role/risk/study: this is a selector test for Clang’s coroutine lowering, especially overload ranking between global aligned allocation and promise-local operators; subtle risk is regressions in overload resolution when both aligned and placement-like coroutine parameters exist.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-alloc-2.cpp`
- Purpose: proves a global placement `operator new(std::size_t, void*)` is not spuriously used for coroutine frame allocation.
- Key items: `resumable::promise_type`, global `operator new(std::size_t, void*)`, coroutine `f1(void*)`; checks fallback to plain `_Znwm` after `llvm.coro.size`.
- Role/risk/study: covers [coroutine allocation lookup scope] behavior; the main failure mode is accidentally matching ordinary global placement-new against coroutine function parameters.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-alloc.cpp`
- Purpose: broad allocation/deallocation codegen matrix for coroutines.
- Key items: custom `std::coroutine_traits` specializations for tags such as `global_new_delete_tag`, `promise_new_tag`, `promise_matching_placement_new_tag`, `promise_delete_tag`, `promise_on_alloc_failure_tag`; checks `llvm.coro.id/alloc/begin/free`, sized delete, promise-local delete, nothrow allocation, and matching placement-new with copied arguments.
- Role/risk/study: this is a core semantic coverage file for promise-scoped allocation rules; most interesting cases are global placement-new exclusion, nothrow path generation for `get_return_object_on_allocation_failure`, and correct operator delete choice when multiple overloads exist.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-always-inline.cpp`
- Purpose: checks inlining behavior around coroutine-generated helper code.
- Key items: `std::awaitable::await_suspend` marked `always_inline`, coroutine `foo`, coroutine function `bar` also marked `always_inline`, and caller `baz`; checks helper wrappers inline the await-suspend call but `bar` itself still becomes a normal callable coroutine.
- Role/risk/study: distinguishes “inline this helper body” from “inline the coroutine function”; regressions here can silently break coroutine splitting assumptions.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-attributes.cpp`
- Purpose: verifies IR attribute attachment on coroutine functions and wrappers.
- Key items: coroutine `foo`, `llvm.coro.save`, generated wrappers `__await_suspend_wrapper__*`; checks `presplitcoroutine`, `nomerge`, and wrapper sample-profile attribute.
- Role/risk/study: attribute propagation matters to later optimization/pipeline behavior; wrapper functions are first-class ABI artifacts in coroutine lowering.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-domination.cpp`
- Purpose: regression test for SSA domination during cleanup generation around `co_await`.
- Key items: awaitable `A` with destructor and templated `await_suspend`, coroutine `f(int)` assigning `x = co_await A{}` then `consume(x)`.
- Role/risk/study: this targets malformed IR from cleanup temporaries; interesting because the source is simple while the bug is in cleanup placement and dominance of stored temporaries.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-elidable.cpp`
- Purpose: tests `[[clang::coro_await_elidable]]` and `[[clang::coro_await_elidable_argument]]`.
- Key items: elidable `Task<T>`, nested `Awaiter`, `FinalAwaiter`, `callee`, `elidable`, `nonelidable`, `addTasks`, `sumAll`, parenthesized expressions, operator overload `operator|`; checks `coro_elide_safe` only on eligible prvalue await chains.
- Role/risk/study: this file drives HALO-style await elision annotations through many AST shapes; key risk is losing elidability through parentheses, packs, or overloaded operators.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-resume-eh.cpp`
- Purpose: validates P0664 exception handling for exceptions thrown after initial suspend, specifically in `await_resume`.
- Key items: `throwing_awaitable`, `throwing_task`, `noexcept_awaitable`, `noexcept_task`; checks synthetic `RESUMETHREW` tracking, catch/unhandled_exception path, and absence of that machinery when `await_resume` is `noexcept`.
- Role/risk/study: this is EH-specific lowering logic, not user-visible semantics only; important study point is that `await_resume noexcept` materially simplifies emitted IR.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-await.cpp`
- Purpose: comprehensive `co_await`/`co_yield` codegen test across scalar, aggregate, complex, lvalue, operator `co_await`, and handle-returning await_suspend forms.
- Key items: awaiters `suspend_always`, `suspend_maybe`, `ComplexAwaiter`, `AggrAwaiter`, `ScalarAwaiter`, `TailCallAwait`; coroutines `f0`, `f1`, `TestComplex`, `TestAggr`, `TestScalar`, `TestOpAwait`, `EndlessLoop`, `AwaitLValue`, `AwaitReturnsLValue`, `TestTailcall`; checks generated wrappers and `llvm.coro.await.suspend.*` variants.
- Role/risk/study: this is a broad behavioral map of Clang’s await lowering. Watch how result category affects storage (`sret`, scalar temps, reference temps) and how `await_suspend` return type picks different intrinsics and control-flow shapes.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-builtins-err.c`
- Purpose: negative test for builtin coroutine API sequencing.
- Key items: invalid `__builtin_coro_alloc/begin/free` before `__builtin_coro_id`, duplicate `__builtin_coro_id`.
- Role/risk/study: ensures front-end diagnostics enforce single-ID and dependency ordering before LLVM intrinsic emission.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-builtins.c`
- Purpose: positive mapping test from Clang coroutine builtins to LLVM intrinsics.
- Key items: `__builtin_coro_id/alloc/noop/size/begin/resume/destroy/done/promise/free/end/suspend`, helper `myAlloc`.
- Role/risk/study: useful as a builtin-to-IR reference sheet; ABI relevance is direct because these builtins name the exact coroutine intrinsic surface.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-cleanup.cpp`
- Purpose: checks promise destruction and frame deallocation on exceptions and on endless-loop coroutines.
- Key items: promise ctor/dtor, `Cleanup`, `may_throw`, coroutines `f` and `g`; dual RUNs with and without `-fassume-nothrow-exception-dtor`.
- Role/risk/study: tests EH-sensitive cleanup graphs, including constructor-failure deallocation and final cleanup after `unhandled_exception`; the flag changes whether `__cxa_end_catch` is invoke vs call.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-dealloc.cpp`
- Purpose: verifies sized global delete is chosen for coroutine frame teardown.
- Key items: global `operator delete(void*, std::size_t)`, simple `task`, coroutine `f`; checks `llvm.coro.free` plus `_ZdlPvm`.
- Role/risk/study: narrow overload-selection regression test for deallocation path.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-dest-slot.cpp`
- Purpose: confirms coroutine lowering eliminates redundant cleanup destination slot state.
- Key items: `coro` promise type, coroutine `f(int)`; checks only the expected phi nodes remain after initial/final suspend cases.
- Role/risk/study: internal CFG cleanliness test. The “risk” is CFG bloat or incorrect cleanup dispatch from residual `cleanup.dest.slot` artifacts.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-destructor-of-final_suspend.cpp`
- Purpose: regression for destroying `final_suspend` awaiter objects correctly.
- Key items: `gen::promise_type::final_awaiter` with nontrivial destructor, `maybe_throwing(bool)`, `no_throwing()`; checks destroy function branches and absence of stray behavior in resume path.
- Role/risk/study: interesting because the final awaiter object lifetime spans split coroutine pieces; bugs here affect destroy ABI, not just source semantics.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-dwarf-O2.cpp`
- Purpose: debug info regression ensuring optimized coroutine resumes still expose `__coro_frame`.
- Key items: `ScalarAwaiter`, coroutine `f`, `-debug-info-kind=limited -dwarf-version=5 -O2`; checks `dbg_value` for `__coro_frame`.
- Role/risk/study: integration point between coroutine splitting and DWARF variable location tracking.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-dwarf.cpp`
- Purpose: baseline DWARF emission test for coroutine source variables and generated wrapper arguments.
- Key items: `MoveOnly`, `MoveAndCopy`, `f_coro`, generated `__await_suspend_wrapper__init/final`; checks `DILocalVariable` entries for user args and `__promise`.
- Role/risk/study: shows how split helper functions get their own debug scopes; copy-only support is explicitly marked unsupported in source comments.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-eh-cleanup.cpp`
- Purpose: EH cleanup lowering test for Windows funclets and Itanium landingpads.
- Key items: `coro_t`, `Cleanup`, `may_throw`, coroutine `f`; separate CHECK prefixes for MSVC and LPAD targets.
- Role/risk/study: good cross-ABI comparison of coroutine exception cleanup. The important integration role is ensuring `llvm.coro.end` lands in the correct funclet/landingpad context.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-elide-thinlto.cpp`
- Purpose: ThinLTO end-to-end test for coroutine heap-allocation elision across TUs.
- Key items: split-file setup, shared `Task` type, callee `task0`, caller `task1`; checks optimized `task1.resume` has no `_Znwm`.
- Role/risk/study: integration test for front-end lowering plus ThinLTO summary/index-driven optimization.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-elide.cpp`
- Purpose: local-TU coroutine elision tests.
- Key items: anonymous `coro` used in `flowoff`, `Task`/`task0`/`task1`; checks `flowoff` becomes trivial and `task1.resume` has no allocation call.
- Role/risk/study: captures two elision triggers: control falling off the coroutine and destruction via owning handle.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-function-try-block.cpp`
- Purpose: verifies coroutine lowering inside a function-try-block.
- Key items: `task` promise type, `task f() try { co_return; } catch(...) {}`; checks suspend plumbing and `return_void`.
- Role/risk/study: function-try-blocks are structurally awkward for coroutine transformation; this ensures body lowering still emits normal coroutine return handling.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro.cpp`
- Purpose: detailed tests for get-return-object (GRO) lifetime, delayed conversion, eager RVO, and CWG2563 behavior.
- Key items: `GroType`, `std::coroutine_traits<int>::promise_type`, coroutine `f`, `invoker`/`g`, `gh148953::Task`/`example`; checks `!coro.outside.frame`, GRO active flag, late conversion to function return type, and eager initialization when GRO matches return object type.
- Role/risk/study: this is one of the densest lifetime tests. Focus on where GRO storage lives, when it is converted/destroyed, and when the front end can elide temporary state entirely.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro2.cpp`
- Purpose: verifies RVO/sret use for `get_return_object`, including allocation-failure paths.
- Key items: templated `promise_type`, `promise_type_with_on_alloc_failure`, `coro`, `coro_two`, coroutines `f(int)` and `h(int)`; checks direct construction into `agg.result`.
- Role/risk/study: ABI-relevant because it validates sret construction destination and split success/failure initialization.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro3.cpp`
- Purpose: tests exact value category preservation of GRO invocation (`decltype(auto) gro = promise.get_return_object()`).
- Key items: `Promise<LValue>`, `Handle<LValue>`, `lvalue()`, `rvalue()`, `wrong()` trap.
- Role/risk/study: very focused CWG2563/value-category test; any accidental copy/move would call `wrong()`.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro4.cpp`
- Purpose: ensures the return object destructor runs only in the ramp function, not resume/destroy pieces.
- Key items: `task` destructor calling `gro_destroy()`, wrapper return type `wrapper`, coroutine `fn()`.
- Role/risk/study: split-function ownership boundary test; regressions duplicate side effects or leak ownership assumptions into resume/destroy stubs.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-halo.cpp`
- Purpose: end-to-end heap allocation elision (HALO) test on a generator pipeline.
- Key items: `generator<T>`, coroutines `seq`, `take_until`, `multiply`, `add`, and `main`; check final optimized `main` returns constant `1190` with no `_Znwm`.
- Role/risk/study: demonstrates real composition of coroutine generators where scalar replacement and coroutine elision erase heap traffic.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-init-await-nontrivial-return.cpp`
- Purpose: checks cleanup/exception tracking for nontrivial `initial_suspend().await_resume()` return values.
- Key items: `NontrivialType`, `NontrivialTypeWithThrowingDtor`, `can_throw::Task`, templated `NoexceptResumeTask<R>`, namespaces `no_throw` and `throwing_dtor`.
- Role/risk/study: subtle point is that noexcept on `await_resume` is not enough if the returned temporary’s destructor can throw; codegen tracks both sources of exceptional cleanup.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-lambda.cpp`
- Purpose: proves a coroutine lambda inside a function template is synthesized correctly.
- Key items: templated `SyncAwait`, local lambda `AwaitAsync`, `Task`, `suspend_always`, call site `f()`.
- Role/risk/study: integration between templates, lambdas, and coroutine transformation; generated lambda coroutine body is emitted as `linkonce_odr`.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-newpm-pipeline.cpp`
- Purpose: checks new pass manager pipeline includes coroutine passes at `-O0` and optimized levels.
- Key items: `-fdebug-pass-manager`, checks for `CoroEarlyPass`, `CoroSplitPass`, `CoroElidePass` at `-O1`, and `CoroCleanupPass`; trivial coroutine `foo`.
- Role/risk/study: pass-order smoke test rather than IR-semantic test.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-only-destroy-when-complete.cpp`
- Purpose: verifies `[[clang::coro_only_destroy_when_complete]]` is attached and enables simplified destroy lowering.
- Key items: attributed return type `A`, promise type `A_promise_type`, coroutine `foo`, destructor objects `dtor`.
- Role/risk/study: optimization contract is strong: destroy is only valid on completed coroutines. If a runtime violates that, optimized destroy code may be unsound.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-param-fake-use.cpp`
- Purpose: regression for `-fextend-variable-liveness` with coroutines.
- Key items: member coroutine `C::f(bool)`, `this` and `b`; checks fake use is emitted only for `this` after `llvm.coro.end`, not for normal copied parameters.
- Role/risk/study: reflects that regular parameters live in the coroutine frame while `this` does not.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-params.cpp`
- Purpose: validates coroutine parameter copying, lifetime, destruction, promise-constructor argument matching, and ABI-specific cases.
- Key items: `MoveOnly`, `MoveAndCopy`, `[[clang::trivial_abi]] TrivialABI`, template `dependent_params`, custom promise constructors, method-returning coroutine, MSVC-ABI `MSParm`; many checks for move construction into frame, later destruction, and promise ctor selection.
- Role/risk/study: this is the main parameter ABI/lifetime reference. Important study points are `!coro.outside.frame` allocas for original callee-destroyed params and delayed use of frame copies in the body.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-promise-dtor.cpp`
- Purpose: checks promise destructor is emitted in MSVC coroutine lowering.
- Key items: `coro_t::promise_type` ctor/dtor, `Cleanup`, `may_throw`, coroutine `f`.
- Role/risk/study: narrow destructor-presence regression; useful when comparing with broader cleanup tests.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-ret-void.cpp`
- Purpose: covers `co_await` + implicit `return_void`, explicit `co_return (void) expr`, and `return_value`.
- Key items: `coro1`, `coro2`, `A`, functions `f`, `f2`, `g`.
- Role/risk/study: study how discarded-value `co_return` still evaluates/destructs the operand before calling `return_void`.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-return-voidtype-initlist.cpp`
- Purpose: regression for `co_return` with braced-init-list into a non-void return-value type under coroutine machinery.
- Key items: obfuscated template setup around `f<std::b<std::c<int,int>>>`, promise `j`, coroutine `J<bc>::bo`, `ax`, `co_return{0, co_await ax(...)}`
- Role/risk/study: exercises complex AST formation rather than readable coroutine logic; key check is that `return_value` gets called on the promise.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-return.cpp`
- Purpose: simple baseline for `co_return` lowering with `return_void` and `return_value`.
- Key items: `std::coroutine_traits<void>`/`int`, functions `f0` and `f1`.
- Role/risk/study: minimal reference for frame allocation, promise storage, return call, and deletion.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-suspend-cleanups.cpp`
- Purpose: tests cleanup generation around suspension during array initialization and during `co_return` in initializer expressions.
- Key items: `Printy`, `coroutine`, `Awaiter`, `ArrayInitCoro`, `ArrayInitWithCoReturn`; checks cleanup activation flags, end-of-init tracking, array destructor path through `await.cleanup`.
- Role/risk/study: one of the more intricate cleanup tests. Important because suspension can occur mid-initializer where partially-constructed array elements must be tracked precisely.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-02.cpp`
- Purpose: verifies cleanup correctness when multiple switch cases each `co_await` and can symmetric-transfer.
- Key items: `Task`, `Awaiter`, `foo`, `bar`; checks each case has separate suspend/cleanup flow and awaiter destruction.
- Role/risk/study: CFG duplication across switch arms is the core stressor; risk is sharing the wrong cleanup or leaking awaiters.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-03.cpp`
- Purpose: checks final-suspend symmetric transfer produces `musttail` in optimized resume code.
- Key items: `Task::promise_type::FinalAwaiter`, `Task::Awaiter`, `task0`.
- Role/risk/study: ABI-sensitive because proper symmetric transfer requires tail-call shape after splitting.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-04.cpp`
- Purpose: same symmetric-transfer property as `-03`, but with additional nontrivial `Task` state (`stuff`).
- Key items: `Task` now stores `handle` and `int stuff`, coroutine `task0`.
- Role/risk/study: guards against layout/state additions breaking tail-call eligibility.

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-unhandled-exception.cpp`
- Purpose: validates `promise_type::unhandled_exception()` invocation for exceptions in coroutine bodies on both MSVC and Itanium EH ABIs.
- Key items: `coro_t`, `Cleanup`, `may_throw`, coroutine `f`.
- Role/risk/study: similar to `coro-eh-cleanup.cpp` but centered on the unhandled-exception hook and subsequent final suspend sequence.

## `sources/llvm-project/clang/test/CodeGenCoroutines/microsoft-abi-operator-coawait.cpp`
- Purpose: MSVC ABI test for member vs free `operator co_await`.
- Key items: `A::operator co_await`, free `operator co_await(B const&)`, function `f`.
- Role/risk/study: ensures mangling/call lowering are correct under Microsoft ABI.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr134409.cpp`
- Purpose: ThinLTO end-to-end regression ensuring coroutine passes still run with fat LTO objects.
- Key items: `BasicCoroutine`, `coro()`, `main()`, checks embedded object globals and optimized trivialized coroutine call.
- Role/risk/study: integration test across Clang driver, LTO embedding, and coroutine optimizations.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr56301.cpp`
- Purpose: regression for await_suspend logic where suspension responsibility may transfer to another thread.
- Key items: `SomeAwaitable::Register`, `Awaiter` with `suspended` flag, `MyTask::await_transform`, coroutine `FooBar`.
- Role/risk/study: key correctness point is conditional frame access: after `Register`, the coroutine may already be resumed/destroyed elsewhere, so generated IR must not touch frame state unconditionally.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr56329.cpp`
- Purpose: optimized-code regression ensuring resumed final suspend is not emitted as reachable code.
- Key items: `Task`, `Promise`, nested awaiters, `Inner`, `Outer`, `_exit(1)` in final-suspend `await_resume`.
- Role/risk/study: checks musttail-only final transfer path; if final suspend were resumable, `_exit` would incorrectly appear on the hot path.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr56919.cpp`
- Purpose: assembly-level regression ensuring destroy functions collapse to pure deallocation.
- Key items: template `Task<void>`, destructor asserting `handle_.done()`, coroutine chain `Qux/Baz/Bar`; checks destroy thunks are just sized-delete jumps.
- Role/risk/study: relies on the library contract that tasks are only destroyed when complete, enabling aggressive jump-table removal.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr59181.cpp`
- Purpose: regression ensuring no conditional cleanup is introduced around `await_suspend` under ASan UAS mode.
- Key items: `Task`, `promise_type::await_transform`, ternary `co_return cond ? Task{ co_await Task{}} : Task{};`
- Role/risk/study: important because added lifetime markers around `await_suspend` could invalidate the intended suspend semantics or sanitizer interaction.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr59221.cpp`
- Purpose: regression that optimized coroutine result propagation does not drop a stored return value.
- Key items: `task<T>` with promise holding `value`, `a()`, `test()`, `foo()`.
- Role/risk/study: the critical observed behavior is preservation of the `42` store across coroutine chaining and optimization.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr59723.cpp`
- Purpose: regression for escape analysis around spawned coroutines and exception edges.
- Key items: executor hierarchy, `bug_task`, `bug_spawn_op`, `bug_spawner`, `bug_spawned_task`, `throwing_fn`; checks `bug_spawned_task` frame is heap-allocated with `_Znwm`.
- Role/risk/study: the source comment explains the bug: `noexcept` on executor `post` hid pointer escape from Clang, enabling wrong allocation assumptions.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr65018.cpp`
- Purpose: optimized symmetric-transfer regression for non-inlineable `await_suspend` in a loop over references.
- Key items: `Awaiter` holding `const int&`, `MyTask`, global `g_array`, coroutine `FooBar`.
- Role/risk/study: key check is `musttail` call through the returned resume address after `await_suspend`; useful when studying reference-valued await transforms.

## `sources/llvm-project/clang/test/CodeGenCoroutines/pr65054.cpp`
- Purpose: O0-shape regression reduced via `opt` that the generated await-suspend wrapper does not re-store state redundantly.
- Key items: same `Awaiter`/`MyTask`/`g_array` pattern as `pr65018`, but RUNs simplify O0 IR before checking.
- Role/risk/study: demonstrates a common test strategy in LLVM: normalize verbose O0 output with a few scalar passes, then assert semantics.

## `sources/llvm-project/clang/test/CodeGenDirectX/Builtins/dot2add.c`
- Purpose: tests lowering of DirectX builtin `__builtin_dx_dot2add`.
- Key items: `_Float16`-based `half2`, `test_dot2add`, check for scalar extraction then `@llvm.dx.dot2add`.
- Role/risk/study: ABI/tooling relevance is explicit intrinsic signature selection from vector frontend syntax.

## `sources/llvm-project/clang/test/CodeGenHIP/amdgcnspirv-uses-amdgpu-abi.cpp`
- Purpose: compares AMDGCN SPIR-V device ABI with native AMDGPU ABI for parameter and return lowering.
- Key items: many `__global__` kernels `k0`..`k7` and `__device__` functions `f0`..`f16`, covering scalars, transparent unions, single-element structs, byref aggregates, vectors, pointers, and sret returns.
- Role/risk/study: this is an ABI conformance matrix. Watch address space differences (`addrspace(2)/(4)/(5)`), byref lowering, and that SPIR-V path intentionally mirrors AMDGPU calling conventions.

## `sources/llvm-project/clang/test/CodeGenHIP/amdgcnspirv-visibility.cpp`
- Purpose: verifies visibility rules for HIP SPIR-V AMDGCN globals and kernels, especially hidden-to-protected upgrades.
- Key items: `__device__`/`__constant__` globals `c/g/e/h`, kernels `foo` and hidden `bar`, `-fapply-global-visibility-to-externs` with default/protected/hidden modes.
- Role/risk/study: integration point between Clang visibility flags and backend requirements for AMD GPU device linkage.

## `sources/llvm-project/clang/test/CodeGenHIP/ballot.cpp`
- Purpose: ensures HIP builtin ballot returns 64-bit on Windows-aux cross compilation too.
- Key items: `__builtin_amdgcn_ballot_w64`, `foo(int)`, AMDGPU GFX9 assembly check.
- Role/risk/study: ABI-sensitive because host C++ `unsigned long` width must not leak into device builtin semantics.

## `sources/llvm-project/clang/test/CodeGenHIP/hip_weak_alias.cpp`
- Purpose: host/device alias emission test for HIP, including weak aliases and mangled targets.
- Key items: host globals/functions `__HostFunc/__HostVar`, device `__One`, shared host+device `__Two`, constexpr `__Three`, overloads `__Four`; checks different alias emission on host vs device.
- Role/risk/study: good reference for how HIP splits host/device IR and how aliasing survives that split. Device also uses addrspace(1) `__hip_cuid_`.

## `sources/llvm-project/clang/test/CodeGenHIP/hipspv-addr-spaces.cpp`
- Purpose: checks HIP SPIR-V address-space mapping for globals, shared/constant memory, literals, and pointers.
- Key items: `__device__ d`, `__constant__ c`, `__shared__ s`, struct `foo_t`, functions `bar`, `baz_d/c/s`, `quz`.
- Role/risk/study: useful address-space cheat sheet: device/constant literals live in addrspace(1), shared in addrspace(3), generic pointer-facing API in addrspace(4).

## `sources/llvm-project/clang/test/CodeGenHIP/hipspv-kernel.cpp`
- Purpose: minimal HIP SPIR-V kernel signature test.
- Key items: `__global__ void foo(float *a, float b)`, check for `spir_kernel` with pointer in addrspace(1).
- Role/risk/study: tiny but useful baseline for kernel function ABI on SPIR-V HIP.

## `sources/llvm-project/clang/test/CodeGenHIP/lit.local.cfg`
- Purpose: local lit config for HIP codegen tests.
- Key items: `config.suffixes = [".cpp", ".hip"]`.
- Role/risk/study: limits test discovery to HIP-relevant suffixes.

## `sources/llvm-project/clang/test/CodeGenHIP/printf-aggregate.cpp`
- Purpose: negative test that device `printf` rejects non-scalar aggregate args.
- Key items: `Struct`, `PrintfNonScalar`, expected warning plus error on `printf("%d", Struct())`.
- Role/risk/study: front-end diagnostic coverage for unsupported lowering cases.

## `sources/llvm-project/clang/test/CodeGenHIP/printf.cpp`
- Purpose: tests hostcall-style device `printf` lowering for AMDGCN and AMDGCN SPIR-V.
- Key items: `foo1`, `foo2`, device string pointer `dstr`; checks `__ockl_printf_begin`, string-length loops, append helpers, pointer/address-space handling.
- Role/risk/study: this is lowered-library ABI, not a normal varargs call. Study how format strings and pointer args are serialized differently on AMDGPU vs SPIR-V addrspace(4).

## `sources/llvm-project/clang/test/CodeGenHIP/printf_nonhostcall.cpp`
- Purpose: tests buffered `printf` lowering (`-mprintf-kind=buffered`) including strict-FP mode.
- Key items: `foo1`..`foo4`, globals of many numeric types including `_Float16`, `__bf16`, `_BitInt`, shared/local pointers; checks `__printf_alloc` buffer sizing and serialized payload layout.
- Role/risk/study: this is effectively ABI documentation for the buffered printf packet format. Risk surface includes size/alignment accounting and promotion rules for uncommon types.

## `sources/llvm-project/clang/test/CodeGenHIP/spirv-amdgcn-ballot.cpp`
- Purpose: SPIR-V AMDGCN variant of the 64-bit ballot test.
- Key items: `foo(int)` returning `unsigned long long`, lowering to `@llvm.amdgcn.ballot.i64`.
- Role/risk/study: confirms the same width guarantee on the SPIR-V HIP path.

## `sources/llvm-project/clang/test/CodeGenHIP/sret-lifetime-markers.cpp`
- Purpose: regression for lifetime markers on sret temporaries in GPU address spaces.
- Key items: templated `SuperScalar<N>`, `atomic_fetch_add`, `add_functor<4>`; checks temporary alloca and `llvm.lifetime.start/end` use alloca AS (`p5` on AMDGPU, `p0` local allocas on SPIR-V), not the sret pointer’s AS.
- Role/risk/study: backend-assertion prevention test around mismatched address spaces during lifetime end emission.

## `sources/llvm-project/clang/test/CodeGenHLSL/basic-target.c`
- Purpose: validates DXIL target triple and datalayout for several HLSL shader model entry kinds.
- Key items: multiple `-triple dxil-pc-shadermodel6.0-*` RUN lines, checks `target datalayout` and normalized `target triple`.
- Role/risk/study: configuration smoke test for HLSL backend targeting.

## `sources/llvm-project/clang/test/CodeGenHLSL/lit.local.cfg`
- Purpose: local lit config for HLSL tests.
- Key items: `config.suffixes = [".c", ".hlsl"]`.
- Role/risk/study: constrains file discovery to HLSL-related sources.

## `sources/llvm-project/clang/test/CodeGenHipStdPar/rdc-does-not-enable-hipstdpar.cpp`
- Purpose: driver test that `-fgpu-rdc` suppresses eager `-amdgpu-enable-hipstdpar`.
- Key items: `clang -### --hipstdpar` command lines with and without `-fgpu-rdc`, `FileCheck` prefixes `NORDC` and `RDC`.
- Role/risk/study: protects whole-program optimization expectations for relocatable device code.

## `sources/llvm-project/clang/test/CodeGenHipStdPar/select-accelerator-code-pass-ordering.cpp`
- Purpose: ensures `HipStdParAcceleratorCodeSelectionPass` runs only post-link, not pre-link LTO.
- Key items: device and non-device `foo/bar`, pass-manager debug output checks.
- Role/risk/study: pass ordering matters because selection before linking would incorrectly prune potentially reachable code.

## `sources/llvm-project/clang/test/CodeGenHipStdPar/unannotated-functions-get-emitted.cpp`
- Purpose: checks `--hipstdpar` changes emission of otherwise unannotated functions in device compilation.
- Key items: plain `extern "C" void foo`, device `bar`; `foo` absent without hipstdpar, present with it.
- Role/risk/study: captures a reachability/selection policy change in hipstdpar mode.

## `sources/llvm-project/clang/test/CodeGenHipStdPar/unsupported-ASM.cpp`
- Purpose: verifies hipstdpar lowers unsupported inline asm to a stub declaration.
- Key items: kernel `foo(int)` containing inline `asm`, check for `@__ASM__hipstdpar_unsupported`.
- Role/risk/study: unsupported constructs are surfaced as helper symbols rather than silently compiled.

## `sources/llvm-project/clang/test/CodeGenHipStdPar/unsupported-builtins.cpp`
- Purpose: same unsupported-lowering pattern for unsupported builtin calls.
- Key items: kernel `foo()` calling `__builtin_ia32_pause`, check for `@__builtin_ia32_pause__hipstdpar_unsupported`.
- Role/risk/study: documents how hipstdpar quarantines host-only builtins.

## `sources/llvm-project/clang/test/CodeGenObjC/Inputs/constant-literal-support.h`
- Purpose: support header defining Objective-C classes used by constant literal codegen tests.
- Key items: `NSNumber`, `NSArray`, `NSDictionary`, `NSString`, protocols, plus “constant” subclasses `NSConstantIntegerNumber`, `NSConstantFloatNumber`, `NSConstantDoubleNumber`, `NSConstantArray`, `NSConstantDictionary` with exposed ivar layouts.
- Role/risk/study: ABI-relevant because literal codegen may hardcode these ivar shapes/class interfaces in test expectations.

## `sources/llvm-project/clang/test/CodeGenObjC/Inputs/literal-support.h`
- Purpose: simpler Objective-C literal support declarations for NSNumber/NSArray/NSDictionary creation APIs.
- Key items: NSNumber category factory methods, `arrayWithObjects:count:`, `dictionaryWithObjects:forKeys:count:`.
- Role/risk/study: this is pure scaffolding for ObjC literal lowering tests.

## `sources/llvm-project/clang/test/CodeGenObjC/Inputs/nsvalue-boxed-expressions-support.h`
- Purpose: support header for boxed-expression codegen tests using `NSValue`.
- Key items: `BOXABLE` structs `NSRange`, `NSPoint`, `NSSize`, `NSRect`, `CGPoint`, `CGSize`, `CGRect`, `NSEdgeInsets`; `NSValue +valueWithBytes:objCType:`.
- Role/risk/study: the important piece is `__attribute__((objc_boxable))`, which drives boxed-expression eligibility.

## `sources/llvm-project/clang/test/CodeGenObjC/attr-strong.c`
- Purpose: tiny Objective-C GC attribute smoke test.
- Key items: `struct s0 * __attribute__((objc_gc(strong))) g0;`, assignment `g0->a = 0`.
- Role/risk/study: minimal source likely intended just to ensure codegen accepts the attribute.

## `sources/llvm-project/clang/test/CodeGenObjC/lit.local.cfg`
- Purpose: marks ObjC codegen tests unsupported on AIX and z/OS.
- Key items: `config.target_triple` filter.
- Role/risk/study: platform gating only.

## `sources/llvm-project/clang/test/CodeGenObjCXX/Inputs/literal-support.h`
- Purpose: C++ Objective-C literal support header parallel to the ObjC version.
- Key items: NSNumber category factory methods and NSArray/NSDictionary creators.
- Role/risk/study: scaffolding for ObjC++ literal tests; contents mirror ObjC support closely.

## `sources/llvm-project/clang/test/CodeGenObjCXX/lit.local.cfg`
- Purpose: marks ObjC++ codegen tests unsupported on AIX and z/OS.
- Key items: same triple filter as ObjC config.
- Role/risk/study: platform gating only.

## `sources/llvm-project/clang/test/CodeGenOpenCLCXX/address-space-castoperators.cpp`
- Purpose: OpenCL C++ regression for `reinterpret_cast` across address spaces without redundant bitcasts.
- Key items: `test_reinterpret_cast`, `__private` and `__generic` refs, checks `addrspacecast` only.
- Role/risk/study: emphasizes combined pointee-type/address-space casting in one operation.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/ddx.c`
- Purpose: builtin-to-intrinsic mapping for SPIR-V `ddx` derivatives.
- Key items: scalar/vector half and float overloads `test_ddx_*`, checks `@llvm.spv.ddx.*`.
- Role/risk/study: straightforward overload coverage by element type and vector width.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/ddy.c`
- Purpose: same builtin mapping coverage for `ddy`.
- Key items: `test_ddy_*` overload family, checks `@llvm.spv.ddy.*`.
- Role/risk/study: symmetric with `ddx`, useful as a completeness pair.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/distance.c`
- Purpose: tests SPIR-V distance builtin lowering for float vectors.
- Key items: `float2/3/4`, `test_distance_float*`, checks `@llvm.spv.distance.v*f32`.
- Role/risk/study: vector-width overload coverage only; no scalar form present in this file.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/faceforward.c`
- Purpose: tests SPIR-V `faceforward` lowering across half/float scalar and vector forms.
- Key items: `test_faceforward_half*`, `test_faceforward_float*`, checks `@llvm.spv.faceforward.*`.
- Role/risk/study: broad type matrix; good example of how Clang picks intrinsic overload names.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/fwidth.c`
- Purpose: tests SPIR-V `fwidth` lowering across half/float scalar and vector forms.
- Key items: `test_fwidth_*`, checks `@llvm.spv.fwidth.*`.
- Role/risk/study: mirrors derivative builtin coverage.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/generic_cast_to_ptr_explicit.c`
- Purpose: verifies explicit generic-pointer casts to private/global/local SPIR-V pointer spaces.
- Key items: SYCL/OpenCL dual-mode setup, `test_cast_to_private/global/local`, checks `@llvm.spv.generic.cast.to.ptr.explicit.p0/p1/p3`.
- Role/risk/study: important address-space lowering reference for SYCL/OpenCL device modes.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/group.c`
- Purpose: tests no-arg group barrier builtin lowering.
- Key items: `test_group_barrier`, `__builtin_spirv_group_barrier`, check for `@llvm.spv.group.memory.barrier.with.group.sync`.
- Role/risk/study: minimal intrinsic mapping test.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/ids_and_ranges.c`
- Purpose: builtin mapping coverage for SPIR-V workgroup/global/subgroup query functions across 32-bit and 64-bit targets.
- Key items: `test_num_workgroups`, `test_workgroup_size/id`, `test_local/global_invocation_id`, `test_global_size/offset`, `test_subgroup_*`; checks width-specific intrinsic variants.
- Role/risk/study: key detail is width selection from target pointer size for many queries, while subgroup queries stay i32.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/length.c`
- Purpose: tests SPIR-V `length` lowering for float vectors.
- Key items: `test_length_float2/3/4`, checks `@llvm.spv.length.v*f32`.
- Role/risk/study: simple vector intrinsic selection coverage.

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/reflect.c`
- Purpose: tests SPIR-V `reflect` lowering for float vectors.
- Key items: `test_reflect_float2/3/4`, checks `@llvm.spv.reflect.v*f32`.
- Role/risk/study: simple vector overload coverage, complementary to `distance`/`length`.
