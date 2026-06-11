## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_firstprivate_codegen.cpp`

This chunk is a FileCheck-heavy Clang codegen test for OpenMP `target teams distribute parallel for` with `firstprivate` data on device outlined functions. The visible checks validate generated LLVM IR for nested OpenMP outlining, runtime calls, context unpacking, firstprivate copies, loop scheduling, and cleanup.

Important visible symbols and patterns:

- `CHECK15` covers a target/device lowering path using 32-bit pointer alignment assumptions (`align 4`).
- `CHECK17` covers a path with 64-bit context slots and pointer alignment (`align 8`), including scalar values widened through `i64` transport.
- Offload entry functions include generated names such as `__omp_offloading_...__Z5tmainIiET_v_l81` and `__omp_offloading_..._main_l99`.
- Nested outlined functions model the `teams` layer and inner `parallel for` layer:
  - `.omp_outlined`
  - `.omp_outlined.omp_outlined`
- OpenMP runtime dependencies checked directly:
  - `__kmpc_fork_teams`
  - `__kmpc_fork_call`
  - `__kmpc_for_static_init_4`
  - `__kmpc_for_static_fini`
- C++ ABI symbols verify constructor/destructor emission:
  - `St` constructor/destructor: `_ZN2StC1Ev`, `_ZN2StC2Ev`, `_ZN2StD1Ev`, `_ZN2StD2Ev`
  - `S<float>` constructor/destructor: `_ZN1SIfEC1ERKS0_2St`, `_ZN1SIfEC2ERKS0_2St`, `_ZN1SIfED1Ev`, `_ZN1SIfED2Ev`
  - `S<int>` constructor/destructor: `_ZN1SIiEC1ERKS0_2St`, `_ZN1SIiEC2ERKS0_2St`, `_ZN1SIiED1Ev`, `_ZN1SIiED2Ev`

The main behavior under test is `firstprivate` materialization. Scalars are stored into local allocas or widened/casted before passing through OpenMP runtime variadic calls. Arrays like `vec` are copied with `llvm.memcpy`, while arrays of non-trivial `S<T>` objects are copied element-by-element using constructors with temporary `St` objects. Corresponding reverse-order destructor loops are checked after `__kmpc_for_static_fini`.

The chunk also checks static scheduling bounds. The generated IR initializes lower/upper bounds, calls `__kmpc_for_static_init_4`, clamps the upper bound to `1`, iterates with `dotomp.iv`, computes `i`, and performs stores into firstprivate local copies. In the `CHECK17` section, the test also verifies volatile handling for `g1`: loads and stores use `load volatile i32` / `store volatile i32`.

Integration role: this file guards Clang’s OpenMP device codegen ABI against regressions in offload context layout, outlined-function signatures, runtime argument packing, constructor/destructor ordering, and firstprivate semantics across teams and parallel regions.

Risks and maintenance notes:

- The checks are intentionally brittle: small IR naming, alignment, attribute, or scheduling changes can require updates.
- Variadic runtime calls are ABI-sensitive, especially where `i32` source values are transported as `i64` in `CHECK17`.
- Non-trivial firstprivate objects must continue using constructors/destructors rather than raw copies, except where the checked IR explicitly uses `memcpy`.
- Cleanup ordering matters: `var` is destroyed before array elements, and arrays are destroyed from the end toward the beginning.
- Study this chunk as a map of OpenMP lowering layers: offload context unpacking, teams fork, distribute scheduling, inner parallel fork, inner for scheduling, body code, runtime finalization, then firstprivate cleanup.
