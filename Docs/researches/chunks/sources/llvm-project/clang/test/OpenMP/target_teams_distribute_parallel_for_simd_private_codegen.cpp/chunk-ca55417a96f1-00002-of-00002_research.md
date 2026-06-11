## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_private_codegen.cpp`

This chunk is LLVM `FileCheck` expectation text for Clang OpenMP device codegen. It validates generated LLVM IR for `target teams distribute parallel for simd` regions involving private variables, constructors/destructors, nested outlined functions, and lambda-like captured state.

Important visible symbols and checks:

- `CHECK15` covers 32-bit pointer/alignment-style IR expectations for template `S<int>` / `S<float>` construction and destruction plus nested OpenMP outlined regions.
- `CHECK17` covers 64-bit pointer/alignment-style IR expectations for a `main_l104` offloading entry and its nested outlined functions.
- Offloading entry symbols use regexes such as `__omp_offloading_[0-9a-z]+_[0-9a-z]+...`, keeping target-specific mangling prefixes flexible.
- Runtime calls checked include:
  - `__kmpc_fork_teams`
  - `__kmpc_fork_call`
  - `__kmpc_for_static_init_4`
  - `__kmpc_for_static_fini`
- Constructor/destructor checks include:
  - `_ZN1SIiEC1Ev`, `_ZN1SIiEC2Ev`
  - `_ZN1SIiED1Ev`, `_ZN1SIiED2Ev`
  - `_ZN1SIfEC2Ev`, `_ZN1SIfED2Ev`
- The IR checks assert private stack allocations for loop/control variables and privates such as `T_VAR`, `VEC`, `S_ARR`, `VAR`, `G`, `G1`, `SIVAR`, `I`, and `REF_TMP`.

The test depends on Clang’s OpenMP lowering, LLVM IR textual form, OpenMP runtime ABI calls, C++ ABI name mangling, and `FileCheck` variable matching. It also depends on expected LLVM metadata shape, especially `!llvm.access.group`, loop metadata references, `!nonnull`, and `!align`.

Integration role: this is a regression test locking down how Clang emits device-side IR for combined OpenMP constructs. The visible checks verify that distributed/team scheduling is lowered through static init/fini runtime calls, that nested parallel work is emitted via `__kmpc_fork_call`, and that private C++ objects are constructed/destructed around the parallel loop body.

Risks and fragility:

- Highly sensitive to IR formatting, temporary naming order, block layout, and ABI/alignment differences.
- Constructor/destructor sequencing is explicitly checked, so legitimate codegen refactors may require careful test updates.
- Metadata checks around access groups and loop metadata make this test sensitive to vectorization/simd metadata changes.
- The chunk begins mid-check, so earlier run lines, source declarations, and target triples are not visible here; avoid drawing conclusions about full test coverage from this partial view alone.

Study notes:

- Follow the nesting: offload entry -> teams outlined function -> parallel outlined function -> inner loop.
- Track `DOTOMP_*` allocas to understand OpenMP loop scheduling state.
- `S_ARR` and `VAR` demonstrate private class-type object lifetime handling.
- The lambda/capture-like `CLASS_ANON` section in `CHECK17` shows pointers to private variables stored into a temporary capture object before invoking the generated call operator.
