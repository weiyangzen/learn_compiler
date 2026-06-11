## `sources/llvm-project/clang/test/OpenMP/target_codegen_registration.cpp`
- Purpose: end-to-end OpenMP offloading registration test for both host and target-device codegen, including PCH round-trips, `-fopenmp` vs `-fopenmp-simd`, and “no target triple” behavior.
- Important symbols/config:
  - `SA`..`SE` and template `ST<x>` deliberately place `#pragma omp target` in methods, ctors, and dtors to force many offload entries.
  - Globals `a1`, `a2`, `b1`, `b2`, `c1`, `d1`, `e1`, `t1`, `t2` exercise `init_priority(500/501/default)` and constructor registration ordering.
  - `bar(int)` triggers all methods plus an extra standalone target region.
  - FileCheck asserts:
    - emitted struct types and global object storage,
    - twelve offloading entry names (`__omp_offloading_*`),
    - `@llvm.global_ctors` layout and priority buckets,
    - `!omp_offload.info` metadata entries,
    - absence of `__tgt_target` in cases that should not emit runtime offload calls.
- Dependencies: Clang cc1 OpenMP front-end, offload registration naming scheme, LLVM IR metadata, host IR handoff via `-fopenmp-host-ir-file-path`.
- Integration role: regression coverage for the contract between semantic OpenMP region discovery, global ctor emission, and host/device symbol registration.
- Risks: very brittle to intentional naming, metadata, ctor-count, or map-entry layout changes; heavily coupled to current offloading ABI conventions.
- Study notes: this is the main “registration matrix” test; read it as host registration coverage first, then target-device weak-definition/metadata coverage.

## `sources/llvm-project/clang/test/OpenMP/target_codegen_registration_naming.cpp`
- Purpose: validates offloading entry naming when target regions appear in a normal function and inside a lambda nested under `parallel`.
- Important symbols/config:
  - `nested(int)` contains:
    - one direct `target` region,
    - a lambda `F` with `parallel` and inner `target`.
  - FileCheck captures function name `[[NNAME]]`, lambda body `[[LNAME]]`, parallel outlined function `[[PNAME]]`, and two offload entries sharing the enclosing function name but different line numbers.
  - Metadata checks require exactly two `!omp_offload.info` entries keyed by function name plus line numbers.
- Dependencies: C++11 lambdas, OpenMP parallel outlining, target region naming, PCH serialization.
- Integration role: proves that nested outlining does not lose the original source-function identity in offload entry naming/metadata.
- Risks: sensitive to mangling changes, lambda naming changes, or different line-number attribution.
- Study notes: useful companion to the previous file if investigating how Clang forms `__omp_offloading_<fileid>_<func>_l<line>` names.

## `sources/llvm-project/clang/test/OpenMP/target_constant_device_codegen.cpp`
- Purpose: checks constant device selection in `target nowait` lowering when the `device(...)` clause is absent vs explicitly `device(1)`.
- Important symbols/config:
  - `foo(int n)` has two empty `target` regions with identical `depend(...)` clauses; one omits `device`, the other uses `device(1)`.
  - FileCheck only asserts the `__kmpc_omp_target_task_alloc` device-id argument: `-1` for default device and `1` for explicit device 1.
- Dependencies: OpenMP task-based target lowering, VLA handling (`double cn[5][n]`), `depend` clause lowering.
- Integration role: regression guard for the runtime task-allocation ABI argument that selects target device.
- Risks: narrow coverage; it validates the device-id constant only, not the full dependence payload.
- Study notes: read as a minimal ABI-value test rather than a general target-data/codegen test.

## `sources/llvm-project/clang/test/OpenMP/target_data_ast_print.cpp`
- Purpose: AST-print canonicalization test for `#pragma omp target data`, across OpenMP 5.0/5.1/6.0 and extension mode.
- Important symbols/config:
  - Template `tmain<T,C>` and `main` exercise many clauses:
    - implicit `map(c)` normalization to `map(tofrom: c)`,
    - `if(target data: ...)` printing,
    - array sections,
    - `always`, `close`, `present`, `self`, `ompx_hold`,
    - nested `target data` containing nested `target`.
  - Preprocessor gates:
    - `OMP51` enables `present`,
    - `OMP60` enables `self`,
    - `OMPX` enables `ompx_hold`.
- Dependencies: Clang AST pretty-printer, OpenMP clause normalization, PCH round-trip.
- Integration role: source-to-AST-print stability test; catches parser/AST/pretty-printer mismatches rather than runtime lowering issues.
- Risks: highly formatting-sensitive; whitespace or canonical spelling changes can break checks.
- Study notes: useful for understanding the printer’s normalized surface syntax, especially default `tofrom` mapping.

## `sources/llvm-project/clang/test/OpenMP/target_data_codegen.cpp`
- Purpose: broad IR codegen suite for `target data` mapping semantics, split into many `CK*` subtests selected by preprocessor macros.
- Important symbols/config:
  - `CK1`: core `target data` begin/end mapper calls for globals, locals, VLAs, explicit devices, conditional mapping, `always`, pointer attachment (`gb.b[:3]`), `close`, `always close`.
  - `CK1A`: `present` and `always close present` map-type bit encodings.
  - `CK2`/`CK4`: member-pointer slice mapping from class methods, including attach entries and conditional/device gating.
  - `CK3`: verifies no target-data runtime calls when no `-fopenmp-targets` was provided.
  - `CK5`/`CK6`: `close` modifier on scalars and deeply nested struct-pointer member accesses.
  - `CK7`: `use_device_ptr` and `use_device_addr` constant sizes/maptypes.
  - `CK8`/`CK9`: `present` propagation through structured mappings and scalar `tofrom`.
  - Shared `ST<T>`, `STT<T>`, globals `gb`, `gc`, nested `S1/S2` provide structured map operands.
- Dependencies: OpenMP runtime entrypoints `__tgt_target_data_begin_mapper`/`end_mapper`, map-type bitmask encoding, pointer-attach/member-of semantics, target-triple width differences.
- Integration role: large regression harness for OpenMP target-data lowering details and offload-map ABI constants.
- Risks: dense and brittle; many checks rely on exact bit flags, ordering of generated arrays, and specific pointer arithmetic patterns.
- Study notes: treat each `CK*` block as an independent focused test rather than one coherent program.

## `sources/llvm-project/clang/test/OpenMP/target_data_device_messages.cpp`
- Purpose: parser/sema diagnostics for malformed or invalid `device(...)` clauses on `target data`.
- Important symbols/config:
  - Covers missing parentheses, empty expressions, unmatched parens, duplicate `device` clauses, non-integral expressions, type-name misuse (`S1`), and invalid negative constants.
  - Explicitly accepts `-2` (`omp_invalid_device`) and `-1` (`omp_initial_device`).
  - `device(ancestor: -10u)` is rejected here as undeclared identifier syntax, showing this directive does not accept that form.
- Dependencies: Clang diagnostic verifier, OpenMP clause parsing/sema.
- Integration role: locks in user-facing diagnostics and accepted constant values for `device`.
- Risks: diagnostic wording and note locations are part of the contract here; sema refactors can cause churn.
- Study notes: this file documents the accepted semantic domain for `target data device(...)` more clearly than the codegen tests.

## `sources/llvm-project/clang/test/OpenMP/target_data_if_logical_codegen.cpp`
- Purpose: verifies correct short-circuit lowering of `if(a && b)` on `target data`.
- Important symbols/config:
  - `if_logical()` computes two booleans through `foo(true)`, then uses `#pragma omp target data if(a && b) map(to: p[0])`.
  - FileCheck asserts:
    - short-circuit CFG with `land.rhs` / `land.end`,
    - shared boolean result `[[TMP2]]` guarding both `begin_mapper` and `end_mapper`,
    - standard two-entry map list for `p[0]` plus attach entry for `p`.
  - Global arrays `@.offload_sizes` / `@.offload_maptypes` are checked directly.
- Dependencies: boolean expression codegen, target-data begin/end mapper lowering, LLVM IR CFG structure.
- Integration role: regression test that the `if` condition is evaluated once with C++ logical semantics and reused consistently.
- Risks: autogenerated checks are verbose and CFG-shape-sensitive.
- Study notes: good small example of target-data conditional lowering without extra language complexity.

## `sources/llvm-project/clang/test/OpenMP/target_data_if_messages.cpp`
- Purpose: diagnostics test for `if` clauses on `target data`, including OpenMP 4.5 directive-name modifiers.
- Important symbols/config:
  - Covers missing/empty expressions, duplicate `if`, bad value references, assignment typo, `if(target data: ...)`, disallowed modifier `for`, and prohibition on mixing a name-modified `if` with additional `if` clauses.
  - `xxx(int)` also verifies normal uninitialized-variable warnings still fire inside the clause expression.
- Dependencies: parser/sema for OpenMP `if` clauses and directive-name modifiers.
- Integration role: captures front-end rules for `target data` `if` clause multiplicity and modifier legality.
- Risks: tied to exact diagnostic policy for modifier combinations.
- Study notes: useful if investigating why `target data` accepts `if(target data: ...)` but then forbids another plain `if`.

## `sources/llvm-project/clang/test/OpenMP/target_data_map_codegen_hold.cpp`
- Purpose: codegen test for the extension map modifier `ompx_hold` on `target data`.
- Important symbols/config:
  - Documents flag meanings in comments, especially `OMPX_HOLD = 0x2000`.
  - `foo(int)` exercises:
    - `map(ompx_hold, to: lb)`,
    - `map(always close ompx_hold, to: lb)`,
    - `map(ompx_hold, tofrom: arg)`,
    - mixed structured mappings where only some members carry `ompx_hold`.
  - Checks exact `@.offload_sizes*` / `@.offload_maptypes*` constants for PPC64LE and i386.
  - Full IR verifies begin/end mapper argument construction, including deep struct pointer chasing.
- Dependencies: `-fopenmp-extensions`, target-data mapper ABI, struct-member attach handling.
- Integration role: ensures the extension-specific bit is encoded and propagated through composite mappings.
- Risks: extension-only behavior; highly coupled to current map-flag bit assignments and pointer traversal order.
- Study notes: compare against `CK8/CK9` and `present` tests to see how modifier bits propagate differently.

## `sources/llvm-project/clang/test/OpenMP/target_data_map_pointer_array_subscript_codegen.cpp`
- Purpose: verifies `target enter data` mapping when the mapped expression is a pointer array subscript or a subscripted pointer field.
- Important symbols/config:
  - `declare target` block defines `MyObject` and global `MyObject *objects`.
  - `main` emits:
    - `map(to: objects[1:1])`,
    - `map(to: objects[1].arr[0:1])`.
  - FileCheck expects two-entry mappings each time:
    - object/data section entry,
    - attach entry for the pointer base (`objects` or `objects[1].arr`).
- Dependencies: declare-target global visibility, pointer-subscript mapping lowering, attach semantics.
- Integration role: regression coverage for pointer-array-section lowering in target data motion, especially nested field accesses.
- Risks: sensitive to base-pointer choice and exact GEP sequence.
- Study notes: concise example of how OpenMP maps a pointee slice and separately maps the owning pointer object.

## `sources/llvm-project/clang/test/OpenMP/target_data_member_codegen.cpp`
- Purpose: checks simple member-pointer mapping in a `target` region.
- Important symbols/config:
  - Struct `S { double *p; }`.
  - `main` uses `#pragma omp target map(s.p)`.
  - FileCheck expects:
    - sizes `[ptr-size, 0]`,
    - map types `[3, 288]`,
    - kernel launch with stored map arrays.
- Dependencies: target-region lowering, implicit mapping of pointer member plus attach/member metadata.
- Integration role: minimal regression for member access mapping in `target` rather than `target data`.
- Risks: tiny test with little surrounding context; exact constant `288` matters.
- Study notes: useful baseline before reading larger member-mapping tests.

## `sources/llvm-project/clang/test/OpenMP/target_data_messages.c`
- Purpose: C-front-end diagnostics for `target data`.
- Important symbols/config:
  - Validates requirement for at least one of `map`/`use_device_ptr`/`use_device_addr` depending on OpenMP version.
  - Rejects `allocate` clause on `target data`, `map(delete: ...)`, `map(release: ...)`, and malformed array sections.
  - Includes control-flow diagnostics around labels/gotos crossing directive regions.
  - `xxx` confirms uninitialized warnings still surface in `map(map)`.
- Dependencies: C-mode parser/sema, version-gated OpenMP rules (`omp45` vs `omp51` verifier prefixes).
- Integration role: user-facing diagnostics regression suite for baseline `target data` syntax/semantics in C.
- Risks: version-dependent expected text; label-scope diagnostics can shift with parser changes.
- Study notes: complements the C++ diagnostics files by covering pure C parsing and versioned clause availability.

## `sources/llvm-project/clang/test/OpenMP/target_data_no_device_codegen.cpp`
- Purpose: ensures `use_device_ptr` degenerates cleanly when compiling without offload targets.
- Important symbols/config:
  - Template `A<T>::foo()` contains `#pragma omp target data use_device_ptr(ptr)`.
  - Non-SIMD and SIMD checks both show no OpenMP runtime calls; the body just loads the stored pointer and copies it to `capture`.
- Dependencies: fallback/no-device OpenMP lowering, template instantiation.
- Integration role: proves host-only compilation preserves ordinary pointer semantics without emitting offload runtime scaffolding.
- Risks: narrow behavior check; mostly useful as a “no target target-data” regression.
- Study notes: compare with `CK3` in `target_data_codegen.cpp`; both validate absence of offload runtime calls when no device support is active.

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_addr_codegen.cpp`
- Purpose: detailed codegen test for `use_device_addr`, including combined `map(...) use_device_addr(...)`, member fields, references, array sections, VLAs, and OpenMP 6.0 `ptr[:]`.
- Important symbols/config:
  - Struct `S` owns scalar `a`, pointer `ptr`, reference `ref`, and array `arr`; `S::foo()` uses `target data` with several `map`/`use_device_addr` operands.
  - `main` repeats the pattern for local float variables and VLA; OMP60 adds `ptr[:]` and `argv[0][:]` mapping.
  - Checks exact `@.offload_sizes*` and `@.offload_maptypes*` constants for both top-level and member-function cases.
  - IR assertions show:
    - construction of baseptr/ptr/size arrays,
    - dynamic size computation for array sections and VLAs,
    - attach entries for pointer bases,
    - no offload runtime under `-fopenmp-simd`.
- Dependencies: OpenMP 5.x/6.0 clause semantics, reference lowering, VLA sizing, map-type flags like `RETURN_PARAM`, `PTR_AND_OBJ`, `MEMBER_OF`, `ATTACH`.
- Integration role: major regression harness for `use_device_addr` lowering and its interaction with normal map entries.
- Risks: extremely sensitive to internal map-entry ordering and exact flag composition; comments already note one suspicious size choice for `ptr[:]`.
- Study notes: one of the best files here for understanding how `use_device_addr` is represented in the mapper ABI.

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_addr_ast_print.cpp`
- Purpose: AST-print test for `use_device_ptr` and `use_device_addr` spellings on `target data`.
- Important symbols/config:
  - `SA::func` prints member-qualified expressions like `this->k`, `this->i`, `this->j`, `this->z`, `this->y`.
  - Template `tmain<T>` checks printing for both scalar and pointer template instantiations.
  - `main` checks mixed `use_device_ptr(z)` and `use_device_addr(i, j, k[:i])`.
- Dependencies: AST pretty-printer, OpenMP clause ASTs, member/reference canonicalization.
- Integration role: verifies source regeneration of these clauses, especially with implicit `this->` qualification and array-section syntax.
- Risks: formatting-sensitive, especially comma spacing and `this->` insertion.
- Study notes: pair with the codegen file above to distinguish printed surface syntax from ABI lowering details.

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_addr_messages.cpp`
- Purpose: diagnostics suite for `use_device_ptr` and `use_device_addr` on `target data`, across OpenMP 4.5 and 5.1 behavior.
- Important symbols/config:
  - Repeated in class method, template, and `main` contexts to catch dependent and non-dependent cases.
  - `use_device_ptr` accepts only pointer or reference-to-pointer expressions (`k`, `z`) and rejects scalars, refs, arrays, objects, constants.
  - `use_device_addr` is entirely rejected in `omp45`, but in later mode also has semantic constraints:
    - `pp[1][1]` rejected because base-pointer is not a variable name / current-class data member.
  - Includes many parser error shapes: missing parens, empty clauses, bad tokens.
- Dependencies: version-gated OpenMP clause availability, semantic classification of valid pointer/address operands.
- Integration role: front-end guardrail for new `use_device_addr` syntax and longstanding `use_device_ptr` restrictions.
- Risks: duplicated coverage makes maintenance noisy, but also catches template-instantiation-specific regressions.
- Study notes: this is the clearest source in the subset for the operand-category rules of both clauses.
