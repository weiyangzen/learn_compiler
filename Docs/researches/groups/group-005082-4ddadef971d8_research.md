## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-deviceresident.cpp`
- Purpose: validates CIR lowering for `#pragma acc declare device_resident` on globals, namespace-scope variables, anonymous-namespace variables, static data members, parameters, locals, pointers, and array sections.
- Important symbols/configuration: `%clang_cc1 -fopenacc -emit-cir -fclangir`; key ops are `acc.declare_device_resident`, `acc.declare_enter`, `acc.declare_exit`, `acc.getdeviceptr`, `acc.delete`, `acc.global_ctor`, `acc.global_dtor`, and `acc.bounds` for `[1:1]` sections.
- Dependencies/integration: exercises CIR object lifetime and scope cleanup generation alongside OpenACC lowering; uses `FileCheck` regexes to tolerate mangled names for namespaces, anonymous namespaces, and static members.
- Risks/study notes: highly order-sensitive and scope-sensitive; the main regression targets are missing ctor/dtor wrappers for globals, incorrect array bound materialization, and misplaced cleanup scopes when multiple `declare` directives are nested inside member/free functions.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-link.cpp`
- Purpose: checks CIR lowering for `#pragma acc declare link`, especially that linked variables get entered into ACC state without the delete/getdeviceptr teardown pattern used by owning clauses.
- Important symbols/configuration: key ops are `acc.declare_link`, `acc.declare_enter`, and function-scope `acc.declare_exit token(...)`; globals only get `acc.global_ctor`, and the file explicitly asserts absence of `acc.global_dtor`.
- Dependencies/integration: covers global, namespace, anonymous-namespace, and function-scope `extern` declarations, so it tests how semantic lookup feeds CIR `cir.get_global` before ACC wrapping.
- Risks/study notes: this is primarily a lifetime-policy test; the critical distinction versus `device_resident`/`present` is “enter only, no per-object delete,” so regressions would show up as extra cleanup IR or wrong symbol resolution for `extern` references.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-present.cpp`
- Purpose: verifies `#pragma acc declare present` lowering for parameters, locals, pointers, and array sections in member and free functions.
- Important symbols/configuration: uses `acc.present` instead of `acc.declare_device_resident`; cleanup still goes through `acc.declare_enter`, `acc.declare_exit`, and `acc.delete`, but with `dataClause = #acc<data_clause acc_present>`.
- Dependencies/integration: tied to CIR stack allocation and cleanup emission, including nested cleanup scopes for split `declare present` blocks and correct bound lowering for `[1:1]`.
- Risks/study notes: main failure modes are wrong clause tagging on `acc.delete`, incorrect nesting of cleanup regions, and mismatches between parameter/local allocas and the ACC operands produced from them.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/enter-data.c`
- Purpose: exercises unstructured `#pragma acc enter data` lowering across `copyin`, `create`, and `attach`, including modifier, `async`, `if`, and `wait` variants.
- Important symbols/configuration: checks `acc.copyin`, `acc.create`, `acc.attach`, followed by `acc.enter_data`; all clause ops carry `structured = false`, with modifiers such as `readonly`, `alwaysin`, and `zero`.
- Dependencies/integration: depends on CIR loads/casts to produce `si32` and boolean-compatible operands for `async(parmVar)`, `if (parmVar == 1)`, and `wait(devnum: ...)`; this is a direct parser-to-dialect coverage file.
- Risks/study notes: clause ordering is deliberately permuted (`async` before/after data clauses, `wait` with queue lists/devnum), so this is sensitive to canonicalization changes and to keeping clause operands consistent between clause op and enclosing `acc.enter_data`.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/exit-data.c`
- Purpose: covers unstructured `#pragma acc exit data` lowering for `copyout`, `delete`, and `detach`, including `async`, `if`, `wait`, `devnum`, and `finalize`.
- Important symbols/configuration: each case starts with `acc.getdeviceptr`, then emits `acc.exit_data`, then the clause-specific terminal op `acc.copyout`, `acc.delete`, or `acc.detach`; `structured = false` is preserved throughout.
- Dependencies/integration: mirrors enter-data semantics but adds clause-specific `dataClause` tagging on `acc.getdeviceptr`, plus propagation of `async`, `wait`, and `finalize` onto both the region-level op and the follow-up data action.
- Risks/study notes: the important ABI/lowering invariant is that the device pointer lookup and the actual exit action stay synchronized; regressions would show up as mismatched modifiers, missing `finalize`, or wrong sequencing between `acc.exit_data` and the trailing clause op.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/firstprivate-clause-recipes.cpp`
- Purpose: spot-checks generated `acc.firstprivate.recipe` IR for complex C++ aggregates, especially multi-dimensional arrays and pointer-shaped data with runtime bounds.
- Important symbols/configuration: recipe symbols include `init`, `copy`, and `destroy` regions; the file checks nested `acc.get_lowerbound`/`get_upperbound`, `cir.ptr_stride`, dynamic `cir.alloca`, `cir.copy`, and reverse-order destructor calls for `CtorDtor`.
- Dependencies/integration: this sits at the intersection of OpenACC clause lowering, CIR aggregate layout/stride math, and C++ lifetime rules; the comment notes broader coverage comes from `private` tests, so this file focuses on recipe-specific edge cases.
- Risks/study notes: extremely brittle to recipe naming, pointer topology construction, and loop direction; the key study point is how CIR builds private storage for sliced pointer trees and destroys elementwise objects in reverse bound order.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/host_data.c`
- Purpose: verifies lowering of `#pragma acc host_data use_device(...)` regions, including multi-operand, `if_present`, `if(cond)`, and array-section forms.
- Important symbols/configuration: uses `acc.use_device` to prepare operands and wraps the lexical block in `acc.host_data`; array sections are expressed through `acc.bounds lowerbound/extent/stride/startIdx`.
- Dependencies/integration: depends on CIR integer-to-bool conversion for `if(cond)` and on correct alloca selection for scalar parameters versus pointer parameters like `arr`.
- Risks/study notes: the array-section case is a good ABI-sensitive example because the clause is attached to the stored pointer variable (`!cir.ptr<!cir.ptr<!s32i>>`), not a materialized element pointer; regressions here often reflect bound or indirection mistakes.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/init.c`
- Purpose: tests standalone `#pragma acc init` lowering and clause normalization.
- Important symbols/configuration: key op is `acc.init`; clauses covered are `device_type`, `if`, and `device_num`, with explicit checks for case-insensitive normalization such as `NVIDIA` -> `#acc.device_type<nvidia>`.
- Dependencies/integration: relies on CIR loads and conversions to produce `i1` for `if(...)` and `si32` for `device_num(...)`; also checks attribute aggregation when multiple `device_type` clauses are present.
- Risks/study notes: small file, but it anchors parser/semantic normalization rules; the main regression targets are device-type canonicalization and stable clause-to-operand ordering on `acc.init`.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/kernels.c`
- Purpose: broad coverage file for `#pragma acc kernels`, spanning region formation, control clauses, device-type specialization, wait/async forms, and attached data clauses.
- Important symbols/configuration: first function checks `acc.kernels` with `default`, `self`, `if`, `num_workers`, `vector_length`, `async`, `num_gangs`, and `wait`; second function checks data operands via `acc.deviceptr`, `acc.nocreate`, `acc.present`, and `acc.attach`, plus trailing cleanup ops like `acc.delete`/`acc.detach`.
- Dependencies/integration: integrates CIR statement lowering inside kernels regions, including a real `while(1)` body, and exercises ACC clause grouping rules where one clause value fans out across multiple `device_type` entries.
- Risks/study notes: this is a syntax-matrix regression test, so exact operand packing and attribute grouping matter a lot; especially sensitive are device-type-scoped clause replication, async/wait propagation, and LIFO cleanup ordering after data-clause kernels regions.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/loop-private-clause.cpp`
- Purpose: validates generation and use of `acc.private.recipe` for scalar and array `private` clauses on OpenACC loops in C++.
- Important symbols/configuration: recipes are emitted for plain scalars, record types, and bounded arrays; notable behaviors are ctor emission for `NonDefaultCtor`, dtor emission for `HasDtor`, `acc.bounds` creation for array sections, and `acc.private ... recipe(...)` operands on `acc.loop`.
- Dependencies/integration: combines C++ object semantics with loop-clause lowering, using CIR `cir.alloca`, `cir.ptr_stride`, `cir.for`, ctor calls, and reverse-order destruction for bounded arrays.
- Risks/study notes: main hazards are recipe symbol stability, correct bound interpretation for `[1]` versus `[1:1]`, and preserving construction/destruction rules across elementwise array privatization; this file is the clearest reference for how typed private recipes get consumed by actual `acc.loop` ops.
