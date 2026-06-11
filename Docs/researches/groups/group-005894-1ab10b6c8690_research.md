## `sources/llvm-project/clang/test/OpenMP/parallel_copyin_combined_codegen.c`
Purpose: LLVM IR codegen test for `copyin` on combined `parallel` forms in C. It checks that a `threadprivate` global (`x`) is copied from the master thread into worker thread-local storage before loop/sections/master bodies execute.

Important symbols/configuration:
- `#pragma omp threadprivate(x)` is the core precondition.
- Test entry points: `test_omp_parallel_copyin`, `test_omp_parallel_for_copyin`, `test_omp_parallel_for_simd_copyin`, `test_omp_parallel_sections_copyin`, `test_omp_parallel_master_copyin`.
- `RUN` uses `%clang_cc1 -fopenmp -emit-llvm` on `x86_64-unknown-linux`; `FileCheck` matches exact IR structure.
- Key runtime/IR hooks: `llvm.threadlocal.address.p0`, `__kmpc_fork_call`, `__kmpc_barrier`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_master`, `__kmpc_end_master`.

Dependencies/integration role:
- Exercises Clang OpenMP lowering against the libomp runtime ABI.
- Verifies the outlined-function calling convention: original TLS address passed into outlined regions, compared against worker TLS address, then copied if different.
- Confirms construct-specific follow-up lowering: static loop scheduling, sections lowering via `switch`, SIMD metadata via `!llvm.access.group`, and `parallel master` master-only execution.

Risks:
- Highly brittle to harmless IR shape changes, runtime call ordering, or metadata naming changes.
- Assumes current lowering strategy for copyin uses pointer comparison plus explicit copy and barrier.
- Target-specific ABI details mean similar tests usually need separate variants per architecture.

Study notes:
- The repeated “copyin.not.master” block is the main pattern to learn.
- The strongest contrast is between `parallel for`/`parallel for simd` and `parallel master`: same copyin prologue, different body lowering.
- The SIMD case is notable for access-group metadata and lack of the final barrier pattern used in plain `parallel for`.

## `sources/llvm-project/clang/test/OpenMP/parallel_copyin_messages.cpp`
Purpose: Sema diagnostics test for malformed or semantically invalid `copyin` clauses in C++.

Important symbols/configuration:
- `RUN` lines cover both `-fopenmp` and `-fopenmp-simd`.
- Type fixtures model copy-assignment accessibility and validity:
  - `S2`, `S3` have accessible assignment.
  - `S4`, `S5` intentionally make assignment unusable/private.
  - `ST<T>::s` is a static template member, not marked `threadprivate`.
- Namespace alias case: `A::x` is `threadprivate`, `B::x` re-exports it.

Dependencies/integration role:
- Exercises parser and semantic checks for `copyin`.
- Confirms that valid `copyin` operands must name `threadprivate` variables and must be assignable.
- Also checks name lookup behavior across `using` declarations and namespaces.

Risks:
- Diagnostic spelling and note locations are intentionally fixed; these tests break on wording changes.
- No runtime behavior is covered; only parsing and semantic rejection/acceptance.

Study notes:
- The accepted case `copyin(B::x)` is important: aliasing a `threadprivate` entity preserves validity.
- The rejected cases separate parse errors, “not a variable name”, “not threadprivate”, and inaccessible `operator=` failures.

## `sources/llvm-project/clang/test/OpenMP/parallel_default_messages.cpp`
Purpose: Sema diagnostics coverage for `default(...)` on `parallel`, including OpenMP-version-specific rules.

Important symbols/configuration:
- Multiple `RUN` lines sweep OpenMP 3.0, 3.1, 4.0, 4.5, 5.0, 5.1, and 6.0 behavior, with `expected` vs `ge40` prefixes.
- File-level globals `x` and anonymous-namespace `y` are used to test default-sharing restrictions.
- `OMP51` and `OMP60` gates add newer `default(firstprivate)` / `default(private)` and variable-category modifier diagnostics.

Dependencies/integration role:
- Validates parser handling of missing/duplicate `default` clauses.
- Validates semantic propagation of `default(none)` to nested regions and variable-use diagnostics.
- Tracks new OpenMP 6.0 modifier syntax such as `default(shared: ...)`.

Risks:
- Version-gated expectations are easy to regress if the standard interpretation changes.
- This file is diagnostic-heavy and sensitive to exact wording and note attachment points.

Study notes:
- The most important semantic pattern is `default(none)` forcing explicit data-sharing attributes, including on nested parallel regions.
- `OMP60` cases are specifically about variable category modifiers being checked, not about ordinary `default(shared)` behavior.
- The trailing class `A` case is mostly a control that unrelated C++ errors still surface normally around OpenMP pragmas.

## `sources/llvm-project/clang/test/OpenMP/parallel_default_variableCategory_codegen.cpp`
Purpose: Codegen test for OpenMP 6.0 variable-category modifiers in `default(shared:...)` on `task` constructs nested inside `parallel masked`.

Important symbols/configuration:
- `RUN`: `%clang_cc1 -fopenmp -fopenmp-version=60 -emit-llvm`.
- Cases cover `default(shared:scalar)`, `default(shared:pointer)`, `default(shared:aggregate)`, and `default(shared:all)`.
- Local state is shaped to expose category handling:
  - scalar `x`
  - pointer `xPtr`
  - aggregate `aggregate[VECTOR_SIZE]`

Dependencies/integration role:
- Confirms Clang classifies captured variables correctly when building task data environments.
- Uses `__kmpc_omp_task_alloc` checks rather than full IR matching, so the test focuses on capture layout and which values are stored into task frames.

Risks:
- Category-based capture lowering is subtle; small frontend representation changes can reorder stores and break checks.
- The test is narrow: it validates a few representative categories, not the full modifier matrix.

Study notes:
- The two `shared:aggregate` tasks differ only by explicit `shared(x)`, which helps isolate implicit category behavior.
- `parallel masked` is just the enclosing execution context; the real subject is task capture lowering under OpenMP 6.0 defaults.

## `sources/llvm-project/clang/test/OpenMP/parallel_firstprivate_codegen.cpp`
Purpose: Large IR regression suite for `firstprivate` lowering in C++ across architectures, language modes, lambdas, blocks, arrays, VLAs, allocators, and object-copy/destruction cases.

Important symbols/configuration:
- Extensive `RUN` matrix:
  - `-fopenmp` and `-fopenmp-simd`
  - 32-bit i386 and 64-bit x86_64
  - ordinary C++, lambdas (`LAMBDA`), blocks (`BLOCKS`), and array/VLA path (`ARRAY`)
  - PCH round-trips
- Core fixtures:
  - `St`: helper object with copy ctor/dtor.
  - `SS`: mixes scalar, bit-field, reference, and array members; constructor contains nested OpenMP regions.
  - `S<T>` / `SST<T>`: template-based object-copy coverage.
  - `g`: volatile aligned global used to make value materialization observable.
- Runtime hooks checked include `__kmpc_fork_call`, `__kmpc_alloc`, `__kmpc_free`, plus `llvm.memcpy`, `llvm.stacksave`, `llvm.stackrestore`.

Dependencies/integration role:
- Verifies how Clang materializes `firstprivate` captures for:
  - scalars passed by value
  - arrays copied into outlined locals
  - class objects copied via copy constructors and later destroyed
  - references lowered as copied referent values
  - VLAs and aligned aggregates, including OpenMP allocator clauses
  - nested lambda/block captures interacting with OpenMP outlining
- Also checks ABI-sensitive differences between i386 and x86_64, especially widened argument passing and alignment.

Risks:
- Extremely brittle: any IR canonicalization, ABI tweak, capture-layout change, or destructor emission change can fail many checks.
- The file mixes many concerns, so failures can be noisy and time-consuming to localize.
- `-fopenmp-simd` paths rely on absence of runtime calls, which is a different kind of invariant from the main codegen checks.

Study notes:
- The two main patterns are “plain scalar firstprivate” and “class/array firstprivate via local copies plus ctor/dtor traffic.”
- `SS` is the densest case: it exercises member access, bit-fields, references, nested regions, and lambda/block capture interaction all at once.
- The `ARRAY` branch is the best place to study VLA copying and OpenMP allocator-backed temporary storage.

## `sources/llvm-project/clang/test/OpenMP/parallel_firstprivate_messages.cpp`
Purpose: Sema diagnostics test for `firstprivate` clause parsing and legality in C++.

Important symbols/configuration:
- Covers both `-fopenmp` and `-fopenmp-simd`.
- Fixtures are chosen to probe copy-constructibility and object completeness:
  - incomplete `S1`
  - copyable const objects/arrays (`b`, `ba`, `c`, `ca`, `da`)
  - inaccessible copy ctors (`S4`, `S5`)
  - `threadprivate` globals `h` and `A::x`
- Includes one warning-only case: uninitialized local `fp` used as `firstprivate`.

Dependencies/integration role:
- Confirms parser behavior for malformed `firstprivate` and `allocate` clauses.
- Confirms semantic rules:
  - entities must be variables
  - incomplete types are rejected
  - const objects can be copied but remain const in-region
  - `threadprivate`/TLS variables cannot be `firstprivate`
  - a variable cannot be both `private` and `firstprivate`

Risks:
- Parser-error bundles in the long mixed `firstprivate ... allocate ...` line are intentionally dense and fragile.
- Warning text for uninitialized use may shift with broader diagnostic changes.

Study notes:
- This file complements the codegen suite by front-loading legality checks.
- The distinction between allowed const copies and forbidden assignment to the copied const object is explicit in the `d` example.
- `firstprivate(j)` where `j` is a reference is accepted; that is a useful edge case to remember.

## `sources/llvm-project/clang/test/OpenMP/parallel_for_ast_print.cpp`
Purpose: AST-print regression test ensuring OpenMP `parallel for` pragmas round-trip back to source form correctly, including newer clause syntax across OpenMP 5.0/5.1/5.2.

Important symbols/configuration:
- `RUN` matrix covers `-fopenmp` and `-fopenmp-simd`, plus version gates for 5.1 and 5.2 and PCH replay.
- `FileCheck` targets printed pragma text, not IR.
- Main fixtures:
  - `S7<T>` and `S8` validate printing of dependent/member names like `a`, `this->a`, `T::a`, `S7<S>::a`.
  - `tmain<T, N>` exercises large clause sets: `schedule`, `default`, `copyin`, `linear`, `allocate`, `lastprivate(conditional:...)`, `order(...)`, `collapse`, `ordered(N)`, `if(parallel: ...)`, `num_threads`, `reduction`.
  - `main` adds `reduction(task,&:d)` and the OpenMP 5.2 `linear(a: step(-5))` spelling.

Dependencies/integration role:
- Tests pretty-printing/AST serialization behavior rather than execution semantics.
- Ensures version-specific clause spellings survive parsing and AST reconstruction.
- Also checks that nested loops under `parallel for` print in the expected structure.

Risks:
- Printing tests are sensitive to whitespace, qualifier normalization, and canonical name spelling.
- Version-gated expected output can regress when Clang changes pretty-printer canonicalization rules.

Study notes:
- The main value is in clause normalization: e.g. `private(a)` printing as `private(this->a)` in member contexts.
- Compare OMP50 vs OMP51/OMP52 around `order(concurrent)` vs `order(reproducible: concurrent)` and `linear(a:-5)` vs `linear(a: step(-5))`.
- The standalone `increment` and `decrement_nowait` functions are small sanity checks for plain `omp for` printing outside larger templates.
