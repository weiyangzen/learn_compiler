## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-reduction-clause-unsigned-int.c`
- Purpose: regression test for CIR lowering of OpenACC `parallel reduction(...)` on `unsigned int`, fixed-size arrays of `unsigned int`, and bounded array sections.
- Important symbols/configuration: `acc_compute`, `%clang_cc1 -fopenacc -emit-cir -fclangir`, and `FileCheck` patterns for `acc.reduction.recipe` names such as `@reduction_add__ZTSj`, `@reduction_add__ZTSA5_j`, and bounded-section variants with `__Bcnt1__`.
- Coverage: scalar reductions check identity initialization and combiner logic for `+`, `*`, `max`, `min`, bitwise ops, and logical ops; logical reductions explicitly verify `int_to_bool`, ternary short-circuit shape, then cast back to `!u32i`.
- Array integration role: whole-array recipes verify CIR synthesizes elementwise loops via `cir.for`, `array_to_ptrdecay`, and `cir.ptr_stride`; bounded array-section recipes additionally verify `acc.data_bounds_ty`, `acc.get_lowerbound`, `acc.get_upperbound`, and scoped init/combine loops over the selected slice.
- Dependencies: CIR dialect ops (`cir.alloca`, `cir.const`, `cir.add`, `cir.mul`, `cir.and`, `cir.or`, `cir.xor`, `cir.ternary`, `cir.for`), ACC ops (`acc.reduction.recipe`, `acc.yield`, bounds helpers), and name mangling for recipe specialization.
- Risks/study notes: this file is sensitive to exact identity values (`0`, `1`, `4294967295`) and loop/index types (`!s64i` for full arrays, `!u64i` for bounded sections); it also leaves the final `[1:1]` section forms mostly unchecked, so coverage there is only indirect.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/data-copy-copyin-copyout-create.c`
- Purpose: checks CIR lowering of OpenACC `data` clauses for `copy`, `copyin`, `copyout`, `create`, and `no_create` on scalar locals/parameters.
- Important symbols/configuration: `acc_data(int parmVar)`, local `localVar1`, and `FileCheck` expectations for `acc.copyin`, `acc.create`, `acc.nocreate`, surrounding `acc.data`, and matching teardown ops (`acc.copyout` or `acc.delete`).
- Coverage: verifies both separate and comma-separated clause lists preserve operand ordering, and that `copy` lowers to `copyin` on entry plus `copyout` on exit, while `copyin/create/no_create` end in `delete` and `copyout` enters with `create`.
- Modifier handling: exercises modifier packing for `capture`, `always`, `readonly`, `zero`, `alwaysin`, and `alwaysout`, checking that unsupported textual variants normalize into the emitted `#acc<data_clause_modifier ...>` attribute set.
- Integration role: validates clause-to-op mapping in CIR OpenACC codegen for the basic data environment path, including attribute emission like `dataClause = #acc<data_clause ...>` and `name = "..."`
- Risks/study notes: the test is mostly structural and does not check runtime semantics; ordering of exit operations is significant and intentionally reversed relative to entry allocation order.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/data.c`
- Purpose: broad syntax/lowering test for `#pragma acc data` with control/configuration clauses rather than copy semantics alone.
- Important symbols/configuration: `acc_data(int cond)`, `default(none|present)`, `async`, `if`, `wait`, `device_type(...)`, `deviceptr`, `present`, and `attach`.
- Coverage: checks conversion of host expressions into CIR/MLIR operand types, e.g. `!s32i -> si32` for async/wait queue IDs and `!s32i -> !cir.bool -> i1` for `if`; verifies multi-`device_type` clause expansion in emitted `acc.data` operands.
- Synchronization/path details: `wait` cases cover bare waits, typed waits, `devnum:` syntax, queue lists, and combined generic/device-specific waits; `async` cases cover default async, numeric async, and device-specific overrides.
- Data operand integration: `deviceptr`, `present`, and `attach` clauses are lowered into dedicated ACC ops before entering `acc.data`, with `present` cleaned up by `acc.delete` and `attach` by `acc.detach`; async/device_type propagate to both setup and teardown where relevant.
- Risks/study notes: this file is a matrix test of clause composition, so it is brittle to printer formatting and operand ordering; it is useful for studying how OpenACC clause precedence/merging appears in CIR, especially when generic and `device_type`-specific variants coexist.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copy.cpp`
- Purpose: tests `#pragma acc declare copy(...)` in C++ for member functions, out-of-line definitions, free functions, locals, parameters, pointers, and array sections, with cleanup-scope correctness.
- Important symbols/configuration: `HasSideEffects`, `Struct::MemFunc1`, `Struct::MemFunc2`, `NormalFunc`, `do_thing`, and array-section bounds built with `acc.bounds lowerbound/extents/stride/startIdx`.
- Lowering model: `declare copy` enters with `acc.copyin` plus `acc.declare_enter`, and exits with `acc.declare_exit token(...)` followed by `acc.copyout`; checks both plain and modified forms (`always`, `alwaysin`, `alwaysout`, `capture`).
- C++ integration role: verifies generated CIR respects object lifetime and scoping by nesting `cir.cleanup.scope` around `declare` regions, including stacked declarations and declarations inside inner compound scopes; constructors for `HasSideEffects` and array construction loops must appear before declaration lowering.
- Array/pointer handling: pointer sections like `ArgHSEPtr[1:1]` and arrays like `LocalHSEArr[1:1]` require explicit bounds objects and use different pointer element types in `varPtr`/`copyout`.
- Risks/study notes: this file is especially sensitive to cleanup placement; the core regression is not just clause lowering but ensuring the generated exit/copyout sequence is attached to the right lexical scope and survives nested blocks and later calls.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copyin.cpp`
- Purpose: validates `#pragma acc declare copyin(...)` for globals, namespace/anonymous-namespace globals, static data members, member functions, and free functions in C++.
- Important symbols/configuration: global/namespace/static objects `GlobalHSE1`, `NSHSE1`, `AnonNSHSE1`, `Struct::StaticMemHSE1`, companion ints and `[5]` arrays, plus function-level tests in `MemFunc1`, `MemFunc2`, and `NormalFunc`.
- Global integration role: top-level `declare copyin` must synthesize `acc.global_ctor` and `acc.global_dtor`; ctor path uses `cir.get_global` + `acc.copyin` + `acc.declare_enter`, while dtor path re-finds the device allocation with `acc.getdeviceptr`, then emits `acc.declare_exit` and `acc.delete`.
- Function/local integration: in local scopes, `declare copyin` lowers to `acc.copyin` + `acc.declare_enter`, then cleanup emits `acc.declare_exit token(...)` and `acc.delete`; no `copyout` is expected because this is copy-in-only behavior.
- Modifier and bounds coverage: tests unmodified, `always`, and `alwaysin` forms, and array-section lowering through explicit `acc.bounds` objects for `[1:1]`.
- Risks/study notes: name matching is intentionally broad for mangled namespace/static-member symbols, so this file mainly guards structural correctness of ctor/dtor synthesis and cleanup nesting rather than exact symbol spelling.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-copyout.cpp`
- Purpose: checks `#pragma acc declare copyout(...)` lowering in C++ for class members, locals, parameters, pointer sections, and nested scopes.
- Important symbols/configuration: same `HasSideEffects`/`Struct` scaffolding as related declare tests, but entry ops are `acc.create` tagged with `dataClause = acc_copyout`, and exit ops are `acc.copyout`.
- Lowering model: `declare copyout` allocates device storage without initial host transfer, using `acc.create` + `acc.declare_enter`; cleanup emits `acc.declare_exit token(...)` followed by `acc.copyout` back to host variables or bounded sections.
- Modifier coverage: verifies `always` and `alwaysout` attribute emission on both creation and copyout, including nested declarations inside out-of-line member and free-function bodies.
- Integration role: confirms CIR uses the same cleanup-scope machinery as `declare copy`/`copyin`, but with distinct entry/exit op selection appropriate for copy-out-only semantics.
- Risks/study notes: because entry is `create` rather than `copyin`, this test is good for distinguishing clause families that otherwise share the same cleanup-token structure; ordering of copyouts relative to nested scopes is the main regression surface.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-create.cpp`
- Purpose: tests `#pragma acc declare create(...)` across globals, namespaces, anonymous namespaces, static data members, member functions, and free functions.
- Important symbols/configuration: top-level globals and `Struct` static members, plus local/function declarations; coverage includes default `create` and `create(zero: ...)`.
- Global integration role: top-level declarations synthesize `acc.global_ctor` and `acc.global_dtor`; ctor uses `acc.create` + `acc.declare_enter`, dtor uses `acc.getdeviceptr` + `acc.declare_exit` + `acc.delete`.
- Function/local integration: local `declare create` similarly emits `acc.create` + `acc.declare_enter` and cleanup-only `acc.delete`; unlike `copyout`, no host copy-back is checked.
- Bounds/modifier details: `[1:1]` sections are represented through explicit `acc.bounds`; `zero` is carried as a modifier on create/delete ops and is checked for globals and locals.
- Risks/study notes: this file separates pure device allocation lifetime from transfer semantics, so it is useful for spotting regressions where the compiler accidentally emits copy ops for `create`; like sibling tests, cleanup nesting is a first-class concern.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-deviceptr.cpp`
- Purpose: verifies `#pragma acc declare deviceptr(...)` lowering for pointer variables in member functions and free functions.
- Important symbols/configuration: pointer-only API (`HasSideEffects *ArgHSE`, `int *ArgInt`, `LocalHSE`, `LocalInt`) and emitted ops `acc.deviceptr`, `acc.declare_enter`, `acc.declare_exit`.
- Lowering model: each declared pointer variable becomes an `acc.deviceptr varPtr(...)` operand; unlike copy/create clauses, teardown only needs `acc.declare_exit token(...)` and no `copyout`, `delete`, or detach op.
- Integration role: ensures device-pointer association participates in the same declaration lifetime scaffolding as other declare clauses, including nested declarations in out-of-line member/free-function scopes and correct cleanup placement around `do_thing()`.
- Dependencies: CIR pointer allocas and stores plus ACC declaration ops; no bounds objects are needed because these are plain pointers, not sections.
- Risks/study notes: this is a narrowly scoped structural test; the main thing to study is that `deviceptr` affects mapping metadata only, so emitted teardown is minimal compared with `copy*`/`create` families.
