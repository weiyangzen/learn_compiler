## `sources/llvm-project/clang/test/OpenMP/threadprivate_codegen.cpp`

**Purpose:**  
This chunk is mostly `FileCheck` expectations for Clang OpenMP C++ code generation, specifically `threadprivate` variables with constructors, destructors, arrays, templates, local statics, and debug info. It validates emitted LLVM IR for runtime registration, per-thread lookup, initialization guards, cleanup paths, and destructor ordering.

**Important symbols and behavior:**

- `main` checks codegen for:
  - `__kmpc_global_thread_num`
  - `__kmpc_threadprivate_cached`
  - `__kmpc_threadprivate_register`
  - C++ guard handling via `__cxa_guard_acquire`, `__cxa_guard_release`, `__cxa_guard_abort`
  - `__cxa_atexit` registration for static destructors
  - exception cleanup with `landingpad`, `resume`, and guard abort
- Threadprivate globals visible in expected IR include:
  - `_ZL3gs1`
  - `_ZL3gs2`
  - `gs3`
  - `arr_x`
  - `_ZN6Static1sE`
  - `_ZN2STIiE2stE`
  - `_ZN2STIfE2stE`
  - `_ZN2STI2S4E2stE`
  - `_ZZ4mainE2sm`
- Generated OpenMP helper functions include:
  - `.__kmpc_global_ctor_..5`
  - `.__kmpc_global_dtor_..6`
  - `.__kmpc_global_ctor_..8`
  - `.__kmpc_global_dtor_..9`
- C++ ABI symbols checked include constructors/destructors for:
  - `S1`
  - `S2`
  - local `main::Smain`
  - `S4`
- Array destruction is checked through reverse iteration loops using `arraydestroy.body` and destructor calls such as `_ZN2S1D1Ev`.

**Dependencies:**  
The expected IR depends on Clang’s C++ ABI lowering, OpenMP runtime ABI calls, Itanium-style mangling, exception handling ABI, and LLVM debug-info emission. The checks are sensitive to LLVM IR spelling, attributes, alignment, `getelementptr` forms, and debug metadata references.

**Integration role:**  
This is a regression test ensuring OpenMP `threadprivate` C++ objects are registered with libomp correctly and accessed through cached per-thread runtime calls. It also verifies that nontrivial initialization and destruction are wired into C++ static initialization and teardown mechanisms.

**Risks:**  

- Very brittle to intentional IR formatting or attribute changes.
- Debug metadata checks such as `!dbg [[DBG...]]` make this especially sensitive to debug-info generation changes.
- Constructor/destructor wrapper naming like `.__kmpc_global_ctor_..8` may shift if surrounding declarations change.
- ABI-affecting changes to guard variables, array destruction lowering, or OpenMP runtime call conventions can require coordinated test updates.

**Study notes:**  
Read this chunk as expected generated IR, not source behavior alone. The key pattern is: each threadprivate object with nontrivial construction gets runtime registration plus ctor/dtor wrappers, while accesses in `main` and `foobar` go through `__kmpc_threadprivate_cached`. Local static initialization additionally uses C++ guard acquire/release/abort and exception cleanup.
