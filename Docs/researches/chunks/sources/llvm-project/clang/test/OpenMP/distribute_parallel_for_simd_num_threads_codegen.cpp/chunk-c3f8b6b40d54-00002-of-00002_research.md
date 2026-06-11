## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_num_threads_codegen.cpp`

Partial view of a Clang OpenMP codegen test containing `FileCheck` expectations for LLVM IR. The chunk validates `distribute parallel for simd` lowering with `num_threads`, especially under target offload and exception-capable C++ code.

Important symbols include `main`, template specializations `_Z5tmainIcLi5EEiv` and `_Z5tmainI1SLi1EEiv`, generated offload entry functions like `__omp_offloading_*_main_l68`, `_main_l74`, and template-region variants at `l52`/`l57`, plus nested `.omp_outlined` functions. C++ helper symbols include `S` constructors/destructors (`_ZN1SC1El`, `_ZN1SC2El`, `_ZN1SD1Ev`, `_ZN1SD2Ev`), conversion operator `_ZN1ScvcEv`, `foo()`, `mayThrow()`, and `__clang_call_terminate`.

The test checks integration with OpenMP and target runtime ABI calls: `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_push_num_threads`, and `__kmpc_fork_call`. Offload setup is checked through `.offload_*` arrays, `__tgt_kernel_arguments`, null mapper/base pointer initialization, argument counts of 1 or 2, trip count `100`, and fallback paths that call the generated host fallback function when `__tgt_target_kernel` returns nonzero.

The core behavioral checks are that combined teams/distribute loops split into an outer static schedule region and an inner parallel-for outlined region. Bounds are initialized as `0..99`, clamped against `99`, use stride `1`, and finish with `__kmpc_for_static_fini`. The generated code must push the intended `num_threads` values: constants such as `2`, `5`, `23`, `1`, and a dynamic value loaded from an `i8` variable or produced through `S::operator char()`.

Exception handling is a major ABI-sensitive part of this chunk. Several outlined functions carry `personality ptr @__gxx_personality_v0`; calls to `foo()` and conversion helpers are emitted as `invoke`, with unwind paths landing in `terminate.lpad` and calling `__clang_call_terminate`. `main` also has cleanup landing pads that destroy `S` before resuming unwinding.

Risks: this is a brittle codegen test by design. Small changes in OpenMP lowering, offload argument packing, lifetime cleanup, loop metadata, generated symbol spelling, exception handling, or runtime ABI field layout can require widespread check updates. The repeated `CHECK9`, `CHECK11`, and `CHECK13` blocks appear to cover different compilation modes/prefixes, so edits must preserve each variant independently.

Study notes: focus on the shape of lowering rather than temporary names. The key invariants are runtime call order, static loop scheduling kind values (`92` outer, `34` inner), correct `num_threads` evaluation before `__kmpc_fork_call`, fallback offload behavior, access-group/loop metadata attachment, and destructor/terminate paths around potentially throwing C++ calls.
