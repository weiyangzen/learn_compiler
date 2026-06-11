## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_num_threads_codegen.cpp`

This chunk is a partial FileCheck-heavy Clang codegen test for OpenMP `distribute parallel for` with `num_threads`, including target offloading paths. The visible content checks generated LLVM IR for host `main`, templated `tmain` instantiations, offload entry wrappers, teams outlined functions, nested parallel outlined functions, C++ object construction/destruction, and exception cleanup behavior.

Important symbols and runtime calls visible:
- `main`, `_Z5tmainIcLi5EEiv`, `_Z5tmainI1SLi1EEiv`: host/template functions that launch OpenMP target kernels via `__tgt_target_kernel`.
- Offload functions named like `__omp_offloading_*_main_l68`, `_main_l74`, `__Z5tmain..._l52`, `__Z5tmain..._l57`: device/kernel entry wrappers.
- `.omp_outlined` functions: teams/distribute regions using `__kmpc_fork_teams`.
- `.omp_outlined.omp_outlined` functions: nested parallel-for regions using `__kmpc_fork_call`.
- `__kmpc_for_static_init_4` / `__kmpc_for_static_fini`: static loop scheduling for distribute and inner parallel loops.
- `__kmpc_push_num_threads`: central assertion point for `num_threads`; checked with constants `2`, `5`, `23`, `1`, and runtime-derived values from `i8`/class conversion.
- `__clang_call_terminate`, `__gxx_personality_v0`, landingpads: verifies EH lowering around throwing calls in OpenMP outlined regions.
- C++ ABI symbols `_ZN1SC1El`, `_ZN1SC2El`, `_ZN1SD1Ev`, `_ZN1SD2Ev`, `_ZN1ScvcEv`: constructor, destructor, and conversion operator for a visible `S`-like structure used in `num_threads` expressions.

Configuration/test structure:
- Multiple check prefixes are visible: `CHECK1`, `CHECK5`, `CHECK9`, `CHECK13`.
- The repeated blocks appear to validate the same semantic lowering under several compiler/run-line configurations, but the actual RUN lines are outside this chunk.
- The IR checks use regex captures for offload symbol instability, globals (`[[GLOB1]]`, `[[GLOB2]]`, `[[GLOB3]]`), attributes, and metadata.
- Target launch argument setup is explicitly checked through `__tgt_kernel_arguments` fields: version-like field `4`, argument counts `1` or `2`, base pointer arrays, pointer arrays, offload sizes/maptypes, trip count `100`, and zeroed launch arrays.

Integration role:
- This test anchors Clang OpenMP codegen behavior for combined `target teams distribute parallel for` style lowering with `num_threads`.
- It verifies interaction between host fallback calls (`omp_offload.failed`), device offload entry functions, teams runtime, nested parallel runtime, loop bounds propagation, and C++ EH/object lifetime.
- It is ABI-sensitive: symbol names, outlined function signatures, argument extension/truncation, pointer alignment, personality functions, and destructor cleanup are all part of the expected output.

Risks and maintenance notes:
- The checks are very brittle because they assert large exact IR sequences with `CHECK-NEXT`; harmless IR reordering, attribute changes, opaque pointer details, or runtime ABI updates can break the test.
- Repetition across `CHECK5`, `CHECK9`, and `CHECK13` increases maintenance cost and makes semantic differences hard to spot.
- `num_threads` expressions involving `i8` are sensitive to sign extension and ABI details; the chunk checks `sext i8` before `__kmpc_push_num_threads`.
- Exception-path checks require constructors/conversions that may throw to route through `landingpad` and `__clang_call_terminate`; cleanup ordering around `_ZN1SD1Ev` is important.
- Offload kernel argument layout checks are useful but fragile if `__tgt_kernel_arguments` evolves.

Study notes:
- Follow the lowering pattern: host function builds kernel args, calls `__tgt_target_kernel`, falls back to direct offload wrapper on failure.
- Device wrapper calls `__kmpc_fork_teams`; teams outlined function initializes the distribute loop and pushes `num_threads`; nested outlined function initializes the parallel-for loop and calls `foo`.
- For class-valued `num_threads`, the compiler constructs a temporary `S`, invokes conversion `_ZN1ScvcEv`, sign-extends the result, calls `__kmpc_push_num_threads`, then destroys the temporary before forking the nested parallel region.
- Loop bounds are passed from distribute to nested parallel as `i64` previous lower/upper bounds, then truncated back to `i32` in the nested outlined function.
