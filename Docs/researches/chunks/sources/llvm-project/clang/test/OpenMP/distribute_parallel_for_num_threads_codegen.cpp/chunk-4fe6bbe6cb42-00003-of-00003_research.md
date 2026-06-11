## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_num_threads_codegen.cpp`

This chunk is LLVM FileCheck expectation text for Clang OpenMP code generation. It verifies emitted LLVM IR for `distribute parallel for` constructs using `num_threads`, especially inside offloaded target/teams regions and templated `tmain<S, 1>` code paths.

Purpose:
- Checks generated outlined OpenMP functions for offloading entry points around source lines `l52` and `l57`.
- Ensures `distribute` uses `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`.
- Ensures nested `parallel for` regions are launched with `__kmpc_fork_call`.
- Ensures `num_threads` is lowered through `__kmpc_push_num_threads` before the fork.

Important symbols and runtime calls:
- `__kmpc_fork_teams`: launches the teams region.
- `__kmpc_for_static_init_4`: initializes static OpenMP loop scheduling.
- `__kmpc_for_static_fini`: finalizes the distributed/static loop.
- `__kmpc_push_num_threads`: sets requested thread count for the following parallel region.
- `__kmpc_fork_call`: launches nested outlined parallel work.
- `@_Z3foov()`: user function called in loop body.
- `_ZN1SC1El`, `_ZN1ScvcEv`, `_ZN1SD1Ev`, `_ZN1SD2Ev`: visible C++ constructor/conversion/destructor symbols for `S`, used to compute dynamic `num_threads` in the `l57` case.
- `__clang_call_terminate` and `__gxx_personality_v0`: exception cleanup/termination support for invoked C++ calls.

Configuration and FileCheck structure:
- The checks are under `CHECK13`, likely one compilation/run configuration among several in the full test.
- Regexes such as `{{__omp_offloading_[0-9a-z]+_[0-9a-z]+}}...` tolerate target-specific offloading symbol prefixes.
- `[[GLOB1]]`, `[[GLOB2]]`, `[[GLOB3]]`, and temporary captures make the checks resilient to exact SSA names while still enforcing IR order.

Integration role:
- This test locks down Clang’s ABI-facing OpenMP lowering contract with the `libomp` runtime.
- It specifically verifies the ordering of `num_threads` evaluation relative to nested parallel region creation.
- The outer outlined teams function distributes chunks using combined lower/upper bounds, then passes those bounds as `i64` arguments to the nested outlined function.
- The nested outlined function truncates previous bounds back to `i32`, initializes another static loop, computes `i`, calls `foo`, and finalizes the loop.

Risks:
- The checks are highly order-sensitive because they use many `CHECK-NEXT` directives.
- Minor IR restructuring, cleanup changes, or OpenMP runtime lowering changes can break this test even if behavior remains equivalent.
- The dynamic `num_threads` case depends on constructor, conversion operator, destructor, and exception-handling lowering; unrelated C++ ABI or EH changes may affect this section.
- The bounds are passed as `i64` then truncated to `i32`, which is expected here for a `0..99` loop but is an important ABI/codegen detail.

Study notes:
- Compare `l52` and `l57`: `l52` pushes constant `num_threads(1)`, while `l57` constructs `S(23)`, calls `S::operator char()`, sign-extends the `i8`, and pushes that value.
- The outer distributed loop uses schedule constant `92`; the inner parallel-for loop uses schedule constant `34`.
- The generated IR clamps upper bounds to `99` before entering each loop.
- Exception paths in the C++ cases terminate via landingpad plus `__clang_call_terminate`, not normal unwinding through OpenMP runtime frames.
