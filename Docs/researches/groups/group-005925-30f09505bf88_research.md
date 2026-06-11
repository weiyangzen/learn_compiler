## `sources/llvm-project/clang/test/OpenMP/target_is_device_ptr_messages.cpp`
- **Purpose:** Negative semantic test for `#pragma omp target is_device_ptr(...)` parsing and clause validation across OpenMP 4.5/5.0, plus `-fopenmp-simd` no-runtime parsing mode.
- **Important symbols/configuration:** `SA::func`, template `tmain<T, I>`, and `main` exercise scalars, references, arrays, pointer refs, structs, and mapping/private/firstprivate conflicts. `// expected-error`, `expected-note`, and `expected-error2` annotations define the diagnostic contract.
- **Dependencies/integration role:** Runs through `%clang_cc1 -verify`; depends on Clang’s OpenMP parser/semantic analysis, not runtime codegen. The duplicated cases in member, template, and non-template contexts ensure instantiation-path diagnostics match direct analysis.
- **Risks/study notes:** This file is sensitive to exact wording and emission count of diagnostics. The interesting edge cases are: arrays are accepted, plain scalars/references are rejected, `map` conflicts with `is_device_ptr`, and `private`/`firstprivate` on the same symbol are explicitly diagnosed.

## `sources/llvm-project/clang/test/OpenMP/target_map_array_of_structs_with_nested_mapper_ast_dump.cpp`
- **Purpose:** AST-dump test for nested mapper expansion when mapping an entire array of structs.
- **Important symbols/configuration:** `C` has `#pragma omp declare mapper(C s) map(to : s.a)`. `D` contains scalar members plus nested `C f`. `foo()` uses `#pragma omp target map(tofrom : sa)`.
- **Dependencies/integration role:** Uses `-ast-dump` plus `FileCheck` to confirm the synthesized `OMPDeclareMapperDecl` for `D` expands to `.e`, `.f`, and `.h`, with implicit mapper parameter `_s`.
- **Risks/study notes:** This is not a runtime test; it locks down AST shape. The key detail is that the nested `C` mapper causes `D`’s implicit mapper to include memberwise mapping entries rather than a flat byte copy.

## `sources/llvm-project/clang/test/OpenMP/target_map_array_of_structs_with_nested_mapper_codegen.cpp`
- **Purpose:** IR/codegen test for mapping an array of `D` where `D` contains nested-mapped `C`.
- **Important symbols/configuration:** Verifies `.offload_sizes = [120, 0]`, `.offload_maptypes = [35, 288]`, host stub emission, outlined target region, and generated mapper functions `.omp_mapper._ZTS1D.default` and `.omp_mapper._ZTS1C.default`.
- **Dependencies/integration role:** Drives `%clang_cc1` with offloading enabled and checks interaction with libomptarget entry points such as `__tgt_target_kernel`, `__tgt_push_mapper_component`, and `__tgt_mapper_num_components`.
- **Risks/study notes:** High brittleness: any mapper layout, maptype bit change, or component ordering change breaks the test. The most useful study area is the generated `D` mapper loop, which decomposes each array element into `e`, nested mapper call for `f`, and `h`, including array-init/delete mapper components.

## `sources/llvm-project/clang/test/OpenMP/target_map_array_section_no_length_codegen.cpp`
- **Purpose:** Codegen coverage for OpenMP 6.0 array-section syntax where the length is omitted, including pointer attachment and nested pointer sections.
- **Important symbols/configuration:** `array_section_no_length_map_clause(float *d, int index)` contains four `target` regions: `d[:]`, `d[2:]`, `f[index][:]`, and `f[index][index+1:]`. The checks validate static and dynamically patched `.offload_sizes*` and `.offload_maptypes*`.
- **Dependencies/integration role:** Exercises target lowering for base pointer entries, attach entries, literal/index captures, and dynamic size computation before `__tgt_target_kernel`.
- **Risks/study notes:** The dynamic final case is the most fragile: size entry 1 is rewritten from a template constant buffer after computing `(index+1)*4` clamped against `4`. Good file for understanding how omitted section lengths become zero-size or runtime-sized mappings.

## `sources/llvm-project/clang/test/OpenMP/target_map_array_section_of_structs_with_nested_mapper_ast_dump.cpp`
- **Purpose:** AST-dump variant of the nested-mapper test, but for an explicit array section `sa[0:2]`.
- **Important symbols/configuration:** Same `C` and `D` definitions as the full-array AST test; the target region maps `sa [0:2]`.
- **Dependencies/integration role:** Confirms that sectioned array mapping still synthesizes the same implicit `D` mapper structure in the AST.
- **Risks/study notes:** The check intentionally focuses on the mapper declaration rather than the map expression itself. This means the regression target is “section mapping still selects the same nested mapper expansion.”

## `sources/llvm-project/clang/test/OpenMP/target_map_array_section_of_structs_with_nested_mapper_codegen.cpp`
- **Purpose:** IR/codegen test for mapping a section `sa[0:2]` of an array of structs with nested mapper support.
- **Important symbols/configuration:** Similar to the full-array codegen test, but host lowering passes a pointer to `sa[0]` while still using mapper `.omp_mapper._ZTS1D.default`; the outlined region mutates `sa[1]`.
- **Dependencies/integration role:** Checks offload argument assembly, mapper table wiring, and the same generated `D`/`C` mapper helpers used for nested member decomposition.
- **Risks/study notes:** The host-side base/pointer difference versus whole-array mapping is the main point to study. The mapper body itself is structurally the same; the regression surface is in section base computation and size propagation.

## `sources/llvm-project/clang/test/OpenMP/target_map_both_pointer_pointee_codegen.cpp`
- **Purpose:** Codegen test for combinations where a local pointer variable and its pointee/section are both mapped in `target` or `target data`.
- **Important symbols/configuration:** `f1` through `f7` cover `map(ptr)`, `map(ptr[2])`, `map(ptr, ptr[0:2])`, order permutations, and `target data`. Checks lock down `.offload_sizes*`/`.offload_maptypes*` and attach entry generation.
- **Dependencies/integration role:** Exercises lowering rules for pointer base entries, pointee entries, `ATTACH`, and begin/end mapper calls for `target data`.
- **Risks/study notes:** Ordering matters semantically but these tests show Clang normalizes to equivalent runtime payloads in several cases. The sharp edge is attach semantics: the pointee map uses the loaded pointer value as base, while the pointer variable itself is separately mapped as a target parameter.

## `sources/llvm-project/clang/test/OpenMP/target_map_both_pointer_pointee_codegen_global.cpp`
- **Purpose:** Same pointer-plus-pointee mapping scenarios as the prior file, but with global `int *ptr` instead of a local variable.
- **Important symbols/configuration:** `f1`–`f7` are structurally identical; the FileCheck expectations differ by using `@ptr` for pointer-variable storage and loads from the global before computing pointee addresses.
- **Dependencies/integration role:** Validates that OpenMP target lowering treats globals correctly when constructing base pointer arrays and attach mappings.
- **Risks/study notes:** Useful for contrasting “map the variable object” versus “map the value loaded from the global.” Regressions here often come from confusing global address-of-`ptr` with the pointee address stored inside `ptr`.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_00.cpp`
- **Purpose:** Baseline implicit-map codegen test for scalar locals captured by `target`, including a helper call from `B::modify`.
- **Important symbols/configuration:** Enabled under `CK1`; many `RUN:` variants cover 32/64-bit, OpenMP 4.5/5.0, and `-fopenmp-simd`. `implicit_maps_integer` checks that local `i` is implicitly captured as a private target parameter with map type `800`.
- **Dependencies/integration role:** Uses `FileCheck` DAG patterns against `__tgt_target_kernel` argument assembly and the outlined target function parameter type.
- **Risks/study notes:** This file establishes the canonical implicit scalar mapping pattern used by later tests. The notable detail is that the kernel receives the scalar by value, not by reference.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_01.cpp`
- **Purpose:** Implicit-map coverage for references: `int &` to scalar and `int *&` to pointer.
- **Important symbols/configuration:** `implicit_maps_reference(int a, int *b)` first targets `++i` where `i` aliases `a`, then `++p` where `p` aliases `b`. The first check expects scalar-by-value style mapping; the second expects pointer-value capture with map type `544`.
- **Dependencies/integration role:** Tests Clang’s distinction between reference-to-scalar capture and reference-to-pointer capture during target lowering.
- **Risks/study notes:** The semantic rule is “map the referenced object/value shape, not the C++ reference wrapper.” This file is useful when debugging whether a reference should decay to scalar copy or pointer payload.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_02.cpp`
- **Purpose:** Minimal implicit-map test for a function parameter scalar used directly inside `target`.
- **Important symbols/configuration:** `implicit_maps_parameter(int a)` increments `a` in the target region. Checks again expect map type `800` and by-value kernel argument passing.
- **Dependencies/integration role:** Serves as a small regression guard for parameter capture independent of locals or references.
- **Risks/study notes:** This is effectively the simplest implicit-scalar mapping case. Any change here likely indicates a broad regression in scalar capture lowering.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_03.cpp`
- **Purpose:** Nested parallel/target mapping test showing how an outer host `parallel` capture feeds an inner `target`, which then launches another `parallel`.
- **Important symbols/configuration:** `implicit_maps_nested_integer(int a)` uses `#pragma omp parallel` around `#pragma omp target`, then another `#pragma omp parallel` inside the target region. Checks differ for 64-bit and 32-bit payload widths.
- **Dependencies/integration role:** Exercises both libomp (`__kmpc_fork_call`) and libomptarget (`__tgt_target_kernel`) lowering in one path, plus outlined function chaining.
- **Risks/study notes:** Key study point is the capture mode transition: host parallel captures `i` by reference, but target capture is by value. This file is sensitive to team/thread metadata as well as offload argument shape.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_04.cpp`
- **Purpose:** Same implicit-scalar mapping baseline as earlier tests, but with a local enum used inside the target body.
- **Important symbols/configuration:** `implicit_maps_nested_integer_and_enum` declares `enum Bla { SomeEnum = 0x09 };`, then updates `i` using both increment and enum addition.
- **Dependencies/integration role:** Confirms that introducing an enum constant in the region does not alter mapping metadata or capture shape for the scalar local.
- **Risks/study notes:** The regression surface is accidental extra capture or different map typing due to enum presence. The checks intentionally show the mapping is unchanged from the plain scalar case.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_05.cpp`
- **Purpose:** Implicit-map test for a host global scalar used inside a target region.
- **Important symbols/configuration:** Global `int Gi;` is modified in `implicit_maps_host_global(int a)`. The checks verify Clang loads the host global value and packages it as an implicit target parameter with map type `800`.
- **Dependencies/integration role:** Tests how host globals participate in capture lowering when they are not explicitly mapped.
- **Risks/study notes:** The 64-bit vs 32-bit checks differ in how the source value is materialized, but the kernel still receives a scalar payload. This file is useful for separating “host global capture” from explicit global variable mapping semantics.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_06.cpp`
- **Purpose:** Implicit-map behavior for `double` scalars, with architecture-dependent lowering.
- **Important symbols/configuration:** `implicit_maps_double(int a)` creates `double d`. On 64-bit, `d` fits in pointer-sized value transport and uses map type `800`; on 32-bit, checks expect map type `673` and by-reference `to` mapping.
- **Dependencies/integration role:** Validates ABI-sensitive target lowering of scalar types larger than pointer width on 32-bit targets.
- **Risks/study notes:** This is a core portability test. The key lesson is that “implicit scalar” is not always passed by immediate value; representation depends on target pointer size and data width.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_07.cpp`
- **Purpose:** Implicit-map coverage for `float`, a scalar that always fits the pointer-sized immediate path in the checked targets.
- **Important symbols/configuration:** `implicit_maps_float(int a)` converts `a` to `float f` and mutates it in a target region. The expected map type remains `800`.
- **Dependencies/integration role:** Serves as the small-floating-point counterpart to the integer baseline and contrasts with the 32-bit `double` special case.
- **Risks/study notes:** Good control case when debugging scalar width heuristics. Unlike `double`, there is no by-reference fallback path here.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_08.cpp`
- **Purpose:** Implicit-map test for fixed-size local arrays.
- **Important symbols/configuration:** `implicit_maps_array(int a)` creates `double darr[2]`. Checks expect size `16` and map type `547` (`tofrom` target parameter plus implicit).
- **Dependencies/integration role:** Verifies that arrays are passed to the kernel as pointers to the aggregate storage, not scalar immediates.
- **Risks/study notes:** The important distinction versus scalars is that implicit array mapping is by storage region with `tofrom` semantics. Useful as a baseline for later VLA and struct-member mapping cases.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_09.cpp`
- **Purpose:** Implicit-map coverage for an uninitialized pointer variable used in a target region.
- **Important symbols/configuration:** `implicit_maps_pointer()` declares `double *ddyn;` and dereferences it in the target. Checks expect zero size and map type `544` (`OMP_MAP_TARGET_PARAM | OMP_MAP_IMPLICIT`).
- **Dependencies/integration role:** Tests pointer-value capture without pointee mapping; kernel receives the pointer directly.
- **Risks/study notes:** This file only validates lowering shape, not runtime correctness of dereferencing an uninitialized pointer. It is specifically about the absence of implicit pointee mapping.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_10.cpp`
- **Purpose:** Defaultmap-driven scalar mapping test for `double _Complex` under OpenMP 4.5 vs 5.x behavior.
- **Important symbols/configuration:** `implicit_maps_double_complex(int a, int *b)` uses `#pragma omp target defaultmap(tofrom : scalar)`. FileCheck has separate prefixes `CK11_4` and `CK11_5`; OpenMP 4.5 expects both the complex scalar and `b` to be mapped `tofrom`, while 5.x changes the pointer treatment to `544`.
- **Dependencies/integration role:** Encodes version-specific lowering differences for complex scalars and pointer parameters when `defaultmap` is active.
- **Risks/study notes:** This is one of the most policy-heavy tests in the set. The main study point is how OpenMP version changes default scalar/pointer mapping rules without changing user code.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_11.cpp`
- **Purpose:** Implicit-map handling for `float _Complex`, including 32-bit size-related lowering differences.
- **Important symbols/configuration:** `implicit_maps_float_complex(int a)` mirrors the `double` scalar-width test. On 64-bit, the complex value is passed as an immediate-sized payload with map type `800`; on 32-bit, it falls back to by-reference `to` mapping with type `673`.
- **Dependencies/integration role:** Combines scalar-width ABI logic with complex-number storage layout checks.
- **Risks/study notes:** This file shows that the deciding factor is total object width, not “complex” as a special category. The kernel-side checks explicitly index into `{ float, float }` storage.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_12.cpp`
- **Purpose:** Implicit-map test for variable-length arrays, including explicit passing of VLA extents alongside the storage pointer.
- **Important symbols/configuration:** `implicit_maps_variable_length_array(int a)` declares `double vla[2][a]`. Checks expect four mapped entries: two implicit scalar extent values, one `tofrom` VLA storage entry, and the trailing null entry.
- **Dependencies/integration role:** Exercises Clang’s VLA lowering, size computation, and target-kernel argument packing for dynamically sized arrays.
- **Risks/study notes:** The salient point is that VLA dimensions are captured as separate scalar parameters. This file is useful when debugging indexing math and total-byte computation for dynamic aggregates.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_13.cpp`
- **Purpose:** Implicit mapping of class members accessed through `this` inside a member function target region.
- **Important symbols/configuration:** Class `SSS` has members `int a; double b;` and method `foo(int c)` containing `#pragma omp target`. Checks verify five map entries: the base `this` object/pointer bookkeeping, member-of map entries for `a` and `b`, scalar capture of `c`, and the null trailer.
- **Dependencies/integration role:** Tests how Clang lowers implicit class-member access into OpenMP member-of mappings, including size metadata and outlined kernel signature `(ptr this, scalar c, dyn_ptr)`.
- **Risks/study notes:** This file is the clearest member-of mapping example in the set. The important nuance is that the target region does not just capture `this` wholesale; it emits structured component mappings for the referenced fields.
