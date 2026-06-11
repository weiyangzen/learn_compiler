## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/reduction-clause-recipes.cpp`
Purpose: FileCheck stress test for CIR OpenACC `acc.reduction.recipe` generation on complex reductions over arrays, pointer trees, and pointer-to-array types. Important symbols: `NoOps`, `do_things`, three reduction sites using `+`, `*`, and `||`; checks cover `init`, `combiner`, and `destroy` regions, bound extraction via `acc.get_lowerbound/get_upperbound`, nested `cir.for`, `cir.ptr_stride`, and destructor calls. Dependencies/integration: exercises Clang OpenACC lowering into CIR/ACC dialect plus C++ object lifetime handling. Risks/study notes: very brittle to IR spelling, mangling, layout, and loop order; useful as a reference for how reduction recipes materialize storage for multidimensional slices and dynamically-sized pointer graphs.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-anon-ns.cpp`
Purpose: verifies `#pragma acc routine` attachment for functions and lambdas in an anonymous namespace. Important symbols: `NSFunc1`, `Lambda1`, `Lambda2`, `force_emit`; function attributes carry `acc.routine_info`, and distinct `acc.routine` ops are emitted for direct and later-qualified pragmas. Dependencies/integration: couples semantic routine collection with CIR emission for unnamed internal-scope entities. Risks/study notes: anonymous-namespace naming/mangling is implementation-sensitive, so the test intentionally pattern-matches rather than hardcodes full names.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-bind.c`
Purpose: C-mode coverage for OpenACC `routine ... bind(...)` lowering, including string binds, identifier binds, and per-`device_type` bind variants. Important symbols: `Func1`..`Func12`, trivial structs `S/U/V`, and checks for `acc.routine` with bound names or symbol references plus device-type annotations. Dependencies/integration: validates pragma parsing, delayed attachment to declarations, and CIR attribute serialization in C mangling mode. Risks/study notes: multi-device bind merging is subtle; this test is a compact map of expected textual encoding for host/nvidia/radeon/multicore combinations.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-bind.cpp`
Purpose: C++ counterpart to routine-bind testing, extended to overloaded signatures, member functions, cv/ref qualifiers, static members, and lambdas. Important symbols: `Func1`..`Func12`, `HasFuncs`, `hasLambdas`; checks hardcode Itanium manglings for bound symbol synthesis such as implicit `this` parameters and lambda closure types. Dependencies/integration: exercises C++ name mangling interaction with OpenACC routine bind lowering in CIR. Risks/study notes: this is highly ABI-sensitive; any mangling or method-qualifier lowering change will break checks, which makes it useful for ABI regression detection.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-clauses.cpp`
Purpose: verifies non-bind routine clauses like `seq`, `worker`, `vector`, `gang`, `gang(dim:N)`, and `nohost`. Important symbols: `Func1`..`Func12`, `Value`; checks assert `acc.routine` op spellings and constant-folded `gang(dim: 2 : i64)` from a `constexpr`. Dependencies/integration: tests clause normalization from pragma parsing through CIR routine metadata emission. Risks/study notes: notable detail is that some `nohost` source occurrences are not repeated in every CHECK line, so the file is more about positive clause emission than exhaustive clause canonicalization.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-device_type.cpp`
Purpose: validates `device_type(...)` scoping and combination with routine level kinds, especially multiple per-device routine entries. Important symbols: `Func1`..`Func14`; checks show how a single routine becomes one `acc.routine` op carrying separate device-type-tagged variants or `gang(dim)` values. Dependencies/integration: exercises clause grouping/merging logic in OpenACC CIR lowering. Risks/study notes: semantics around repeated `gang` clauses and mixed device partitions are easy to regress; this file is a concrete expected serialization table.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-globals.cpp`
Purpose: tests `#pragma acc routine` on global-scope lambdas and function declarations, including repeated pragmas on the same entity. Important symbols: `Lambda1`, `Lambda2`, `GlobalFunc1`, `GlobalFunc2`, `force_emit`; `acc.routine_info` contains multiple routine refs when duplicated. Dependencies/integration: confirms routine metadata accumulation before emission. Risks/study notes: duplication is intentional here; this distinguishes “multiple routine attributes preserved” from deduplication behavior.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-globals2.cpp`
Purpose: more global routine attachment cases, mixing repeated forward declarations, duplicated pragmas, redeclarations, and later definitions. Important symbols: `GlobalFunc4`..`GlobalFunc7`, `force_emit`; checks ensure each declaration-associated pragma contributes to final `acc.routine_info`. Dependencies/integration: stresses delayed declaration merging in Sema/CodeGen before CIR emission. Risks/study notes: especially useful for understanding whether pragmas on declarations are replayed onto the eventual definition.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-locals.cpp`
Purpose: verifies local-scope routine pragmas applied inside a function to globals and local lambdas. Important symbols: `GlobalFunc`, `InFunc`, `Lambda1`, `Lambda2`. Dependencies/integration: tests that local pragma context still records routine metadata on the referenced callable and that emission happens only once when call sites force materialization. Risks/study notes: scope-sensitive pragma attachment is easy to mishandle; this file isolates that path.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-members.cpp`
Purpose: covers routine pragmas on member functions, static member functions, static constexpr lambdas, and out-of-class qualified references. Important symbols: `S::MemFunc1/2/3`, `StaticMemFunc1/2/3`, `StaticLambda1/2`, `force_emit`. Dependencies/integration: combines member lookup resolution with routine metadata emission. Risks/study notes: useful for studying how direct in-class pragmas and later qualified pragmas stack, especially for `S::MemFunc2` and `S::StaticLambda2`.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-ns.cpp`
Purpose: namespace-scope variant of routine tests for functions and lambdas. Important symbols: `NS1::NSFunc1`, `NS1::Lambda1`, `NS1::Lambda2`, `force_emit`. Dependencies/integration: verifies qualified lookup through namespaces and accumulation of multiple routine refs on the same function. Risks/study notes: mostly mirrors anonymous/global tests, but with explicit namespace qualification in pragmas.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-templ.cpp`
Purpose: ensures function template instantiations inherit routine metadata when a primary template is marked `#pragma acc routine seq`. Important symbols: templated `func<T>()`, `use()`, and separate checks for `int` and `float` instantiations. Dependencies/integration: touches template instantiation plus per-instantiation CIR function emission. Risks/study notes: this is a minimal proof that routine metadata is attached to specializations, not just the template pattern.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/serial.c`
Purpose: exhaustive CIR test for OpenACC `serial` directive lowering, including control clauses, async/wait/device_type interactions, and data clauses. Important symbols/configuration: `acc_serial`, `acc_serial_data_clauses`; checks cover `acc.serial`, `self`, `if`, `default`, `async`, `wait`, `deviceptr`, `no_create`, `present`, `attach`, plus cleanup ops like `acc.delete`/`acc.detach`. Dependencies/integration: drives front-end expression conversion into CIR boolean/int forms and ACC data op construction. Risks/study notes: broad surface area and textual fragility; especially good for learning clause-to-op mapping and cleanup ordering.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/set.c`
Purpose: verifies lowering of the OpenACC standalone `set` directive. Important symbols: `acc_set`; checks cover `device_type`, `default_async`, `device_num`, and `if`, including expression conversion to CIR/LLVM scalar types. Dependencies/integration: standalone directive path rather than structured region emission. Risks/study notes: small but important because `set` has no body and relies entirely on correct directive op assembly.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/shutdown.c`
Purpose: tests OpenACC `shutdown` directive emission with device filtering and optional `if`/`device_num`. Important symbols: `acc_shutdown`; checks normalize case-insensitive device names and emit `acc.shutdown` attributes. Dependencies/integration: standalone directive lowering plus boolean/int clause conversion. Risks/study notes: case-folding of device names is explicitly under test here.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/update.c`
Purpose: large coverage test for OpenACC `update` lowering for `device`, `host`, and `self` data movement, with waits, async, `if_present`, and device-type specialization. Important symbols: `acc_update`, operands `parmVar` and `ptrParmVar`; checks show `acc.update_device`, `acc.getdeviceptr`, `acc.update`, and follow-up `acc.update_host`. Dependencies/integration: exercises sequencing between regionless directive ops and companion data transfer ops in CIR ACC dialect. Risks/study notes: ordering matters, especially reverse-order host updates and consistent propagation of `dataClause`/`structured=false`.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/wait.c`
Purpose: validates standalone OpenACC `wait` directive emission. Important symbols: `acc_wait`; checks cover plain wait, queue lists, `devnum:`, `async`, and `if` variants. Dependencies/integration: clause parsing and scalar conversion only, no structured region. Risks/study notes: syntax variants like `queues:` and `devnum:` are easy parser regressions; this file is a compact matrix.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/barrier.c`
Purpose: minimal OpenMP CIR test ensuring `#pragma omp barrier` emits `omp.barrier` between surrounding calls. Important symbols: `before`, `after`, `emit_simple_barrier`. Dependencies/integration: sanity check for structured insertion in statement order. Risks/study notes: intentionally tiny smoke test; good first reference for OpenMP CIR directive op shape.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/decl-not-yet-implemented.c`
Purpose: negative test asserting CIR codegen rejects `#pragma omp threadprivate` with a NYI diagnostic. Important symbols: global `a` and expected error text `OMPThreadPrivateDecl`. Dependencies/integration: uses `-verify` instead of FileCheck, so the contract is diagnostic wording. Risks/study notes: diagnostic string is part of the test surface and therefore refactor-sensitive.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/emit-device-functions.cpp`
Purpose: compares CIR, CIR-to-LLVM, and original Clang LLVM emission for OpenMP target-device filtering of functions. Important symbols: `regular_func`, `caller`, `S` ctor/dtor, `host_only_func`, `host_device_type_func`, `transitive_callee`, `calls_transitive`. Dependencies/integration: ties CIR emission policy to existing `CGOpenMPRuntime` behavior on `-fopenmp-is-target-device`. Risks/study notes: test is about which functions are emitted, not just annotations; it guards transitive reachability and host-only suppression.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/not-yet-implemented.c`
Purpose: grouped negative tests for unimplemented OpenMP CIR features. Important symbols: `do_things`, rejected `critical`, `single`, and `parallel if(i)` clause lowering. Dependencies/integration: `-verify` asserts both directive-class NYI and clause-kind NYI diagnostics. Risks/study notes: this file documents current unsupported surface and intended granularity of failure messages.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/omp-llvmir.c`
Purpose: end-to-end comparison of a simple OpenMP parallel loop across CIR, CIR-lowered LLVM IR, and original Clang LLVM IR. Important symbols: `main`, outlined parallel helper, `%__kmpc_fork_call`; CIR side shows `omp.parallel` plus `cir.for`, LLVM side shows outlined function ABI. Dependencies/integration: validates both CIR frontend generation and lowering pass behavior against legacy codegen. Risks/study notes: useful study artifact for the current structural mismatch between CIR-lowered LLVM and OGCG while preserving semantics.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/omp-module-attrs.c`
Purpose: checks module-level CIR attributes for OpenMP compilation modes. Important configuration: host vs target-device triples, `-fopenmp-targets`, `-fopenmp-assume-*`, `-fopenmp-force-usm`; checks expect `omp.is_gpu`, `omp.is_target_device`, `omp.target_triples`, `omp.flags`, and `omp.requires`. Dependencies/integration: validates frontend module metadata, not function bodies. Risks/study notes: this is configuration-sensitive; it documents the module attribute contract for downstream passes.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/parallel.c`
Purpose: OpenMP `parallel` directive coverage in CIR, including empty/body forms and `proc_bind` variants, while accepting current NYI gaps in clause handling. Important symbols: `emit_simple_parallel`, `parallel_with_operations`, `proc_bind_parallel`; checks assert `omp.parallel` blocks and inline body code. Dependencies/integration: region emission plus limited clause serialization (`proc_bind`). Risks/study notes: comments note current clause/CapturedStmt NYI diagnostics, so this test is transitional and may need updates once capture lowering lands.

## `sources/llvm-project/clang/test/CIR/Driver/clangir.c`
Purpose: driver-level test for forwarding `-fclangir` to `-cc1` on source and LLVM IR inputs. Important configuration: `%clang -###`, `-S`, `-x c`, `-x ir`; `foo()` is only a placeholder TU. Dependencies/integration: exercises driver argument plumbing, not CIR generation itself. Risks/study notes: frontend intentionally ignores `-fclangir` for LLVM IR later; this test only ensures the driver still forwards it.

## `sources/llvm-project/clang/test/CIR/Lowering/array.cpp`
Purpose: verifies ClangIR-to-LLVM lowering for global and local arrays, nested arrays, partial initializers, pointer arrays, and array-typed parameters. Important symbols: globals `a`..`f`, `b/bb`, functions `func`..`func9`, and private constant initializer blobs used with `llvm.memcpy`. Dependencies/integration: exercises constant emission, aggregate layout, GEP indexing, and parameter decay to pointers. Risks/study notes: comments/checks expose current lowering strategy choices such as memcpy from private constants and special packed form for partially-initialized globals.

## `sources/llvm-project/clang/test/CIR/Lowering/basic.cpp`
Purpose: basic scalar-return lowering sanity test for CIR-to-LLVM. Important symbols: `f1`..`f4`; checks show allocas for retval and parameters, then load/store/ret sequences. Dependencies/integration: minimal lowering coverage for uninitialized locals, const locals, and by-value params. Risks/study notes: `f1` intentionally reads an uninitialized local; this is about structural lowering, not semantic correctness.

## `sources/llvm-project/clang/test/CIR/Lowering/func-simple.cpp`
Purpose: simple function lowering coverage from CIR to LLVM for multiple return types and nested scope returns. Important symbols: `empty`, `voidret`, `intfunc`, `scopes`, `longfunc`, `unsignedfunc`, `ullfunc`, `boolfunc`. Dependencies/integration: validates return-slot lowering and dead-unreachable/trap handling after nested early return. Risks/study notes: `boolfunc` shows the current i8 storage plus trunc-to-i1 convention.

## `sources/llvm-project/clang/test/CIR/Lowering/global-var-simple.cpp`
Purpose: broad global-variable lowering matrix for integer, floating, pointer, function-pointer, `_BitInt`, and character types. Important symbols: many globals from `c` through `fpvar`; comments note known mismatches with OGCG for `_BitInt` layout/alignment. Dependencies/integration: regression coverage for LLVM type selection and initializers in CIR lowering. Risks/study notes: the explicit “incorrect IR lowering” note makes this a live discrepancy tracker, not just a conformance test.

## `sources/llvm-project/clang/test/CIR/Lowering/hello.c`
Purpose: smoke test that plain global ints survive CIR-to-LLVM lowering unchanged. Important symbols: globals `a` and `b`. Dependencies/integration: minimal end-to-end lowering sanity. Risks/study notes: intentionally tiny baseline useful when debugging larger lowering regressions.

## `sources/llvm-project/clang/test/CIR/Lowering/local-vars.cpp`
Purpose: checks lowering of initialized and uninitialized local scalar variables across integer, floating, and bool types. Important symbols: `test` and locals `i/l/f/d/b1/b2/...`. Dependencies/integration: validates stack allocation types, alignments, and literal stores. Risks/study notes: comment records a known alignment issue for i64 stores, so failures here may distinguish expected debt from new regressions.

## `sources/llvm-project/clang/test/CIR/Lowering/unary-expr-or-type-trait.cpp`
Purpose: verifies constant folding of `sizeof` and `alignof` into lowered LLVM stores. Important symbols: `foo`, `foo2`, local unsigned-long temporaries. Dependencies/integration: tests semantic constant evaluation feeding CIR lowering. Risks/study notes: array cases are useful because they check total size vs base alignment behavior.

## `sources/llvm-project/clang/test/CIR/Transforms/idiom-recognizer.cpp`
Purpose: harness test ensuring the CIR idiom recognizer pass runs and prints an IR dump banner. Important configuration: `-mmlir --mlir-print-ir-after-all -clangir-enable-idiom-recognizer`. Dependencies/integration: pass-pipeline smoke test only; there is no source construct under inspection. Risks/study notes: because it checks only the pass name/banner, it will not catch missed optimizations, only pass registration/execution.

## `sources/llvm-project/clang/test/CIR/emit-actions.cpp`
Purpose: validates that `-fclangir` supports multiple final emission actions: assembly, LLVM bitcode, and object file. Important symbols/configuration: global `x = 1`, target x86, `llvm-dis`, `llvm-objdump`, and `REQUIRES: x86-registered-target`. Dependencies/integration: driver/frontend/backend integration across emit modes. Risks/study notes: target-specific assembly/object checks are intentionally narrow and may need duplication for other targets later.

## `sources/llvm-project/clang/test/CIR/func-linkage.cpp`
Purpose: compares CIR and LLVM linkage emission for functions with external, declaration-only, static, inline, and anonymous-namespace linkage. Important symbols: `a`..`f`, `reference_funcs`; checks cover CIR flags like `dso_local`, `internal`, `private`, `linkonce_odr`, `comdat`. Dependencies/integration: tests symbol linkage mapping from C++ semantics into CIR and LLVM. Risks/study notes: declarations like `extern void b();` are emitted as CIR function declarations with `private` visibility markers, so this is useful when auditing CIR’s declaration syntax.

## `sources/llvm-project/clang/test/CIR/func-simple.cpp`
Purpose: direct CIR emission counterpart to the LLVM lowering simple-function tests. Important symbols: same function set plus `floatfunc` and `doublefunc`; checks show CIR types (`!s32i`, `!u64i`, `!cir.bool`, `!cir.float`) and explicit return-slot patterns. Dependencies/integration: validates frontend CIR generation before lowering. Risks/study notes: `scopes()` ends in `cir.trap` after an early `cir.return`, revealing current unreachable modeling in CIR.

## `sources/llvm-project/clang/test/CIR/global-var-linkage.cpp`
Purpose: linkage mapping test for globals in CIR and LLVM. Important symbols: `aaaa`, `bbbb`, `cccc`, `dddd`, `reference_vars`; covers external, static/internal, inline/linkonce_odr, and `[[gnu::selectany]]` weak_odr comdat. Dependencies/integration: frontend symbol semantics to CIR global op attributes. Risks/study notes: compact reference for how C++ storage/linkage attributes appear textually in CIR.

## `sources/llvm-project/clang/test/CIR/lit.local.cfg`
Purpose: per-directory lit gating for CIR tests. Important configuration: if `config.root.clang_enable_cir` is false, mark tests unsupported. Dependencies/integration: prevents CIR suite from running on builds without CIR enabled. Risks/study notes: tiny but essential infrastructure; failures here would silently skew test coverage.

## `sources/llvm-project/clang/test/CIR/mlirargs.c`
Purpose: tests MLIR command-line option forwarding and error reporting paths. Important configuration: intentionally misspelled MLIR flags to check parser diagnostics, plus driver `-###` check for forwarding `-mmlir -mlir-disable-threading`. Dependencies/integration: driver to cc1 flag plumbing and MLIR option parser surface. Risks/study notes: diagnostic text is exact and user-facing, so parser wording changes will require updates.

## `sources/llvm-project/clang/test/CIR/mlprint.c`
Purpose: ensures MLIR/CIR and LLVM pass manager dump hooks work when printing IR after all passes. Important symbols: `foo`, with checks for `CIRCanonicalize`, `ConvertCIRToLLVMPass`, and final LLVM IR dump. Dependencies/integration: validates pass-pipeline observability rather than semantics. Risks/study notes: highly dependent on pass names; useful for debugging pipeline wiring.

## `sources/llvm-project/clang/test/CMakeLists.txt`
Purpose: main CMake entrypoint configuring Clang’s test suites and dependencies. Important configuration: canonicalizes many build booleans, conditionally adds CIR tools (`cir-opt`, `cir-translate`, `mlir-translate`) when `CLANG_ENABLE_CIR`, sets up lit site configs, optional Valgrind args, and assembles `CLANG_TEST_DEPS`. Dependencies/integration: central test infrastructure glue between LLVM/Clang build settings, tools, and lit suites. Risks/study notes: broad blast radius; changes here affect test discoverability and prerequisites across the entire Clang test tree.

## `sources/llvm-project/clang/test/CXX/basic/basic.def.odr/p1-var.cpp`
Purpose: semantic regression test for ODR variable redefinition rules. Important symbols: globals `i`, `j`, `k`, `l`; `-verify` notes ensure duplicate definitions diagnose exactly once. Dependencies/integration: parser/Sema diagnostic behavior only. Risks/study notes: the “don’t emit diagnostic twice” case on `l` is the most targeted behavior.

## `sources/llvm-project/clang/test/CXX/basic/basic.def.odr/p2-typeid.cpp`
Purpose: tests potentially-evaluated status for `typeid` operands, including polymorphic vs non-polymorphic cases and C++20 `consteval` interactions. Important symbols: `Poly`, `NonPoly`, template `X`, namespace `unevaluated`, `null_s/make_s/null_t/make_t`. Dependencies/integration: semantic rules around ODR-use, constant evaluation, warnings for side effects under `typeid`, and template instantiation diagnostics. Risks/study notes: combines several subtle standards rules; do not treat it as a single-feature test.

## `sources/llvm-project/clang/test/CXX/basic/basic.def.odr/p2.cpp`
Purpose: tests ODR-use detection for local constexpr variables through various expression forms. Important symbols: `a`, `arr`, `S`, `s`, `ps/psr`, nested `Inner::test`. Dependencies/integration: Sema’s ODR-use analysis across subscripting, member access, pointer-to-member, comma, conditional, and parenthesized expressions, gated by language version. Risks/study notes: comments highlight known FIXME areas; this file documents the intended edge cases more than runtime behavior.

## `sources/llvm-project/clang/test/CXX/basic/basic.def/p2.cpp`
Purpose: checks deprecated out-of-class definitions of `static constexpr` data members in C++17. Important symbols: anonymous-namespace structs `A` and `B`, definitions `const int A::n` and `constexpr int B::m`. Dependencies/integration: warning diagnostics under `-Wdeprecated`. Risks/study notes: tiny standard-evolution test; exact warning presence matters.

## `sources/llvm-project/clang/test/CXX/basic/basic.def/p4.cpp`
Purpose: verifies diagnostics for used-but-undefined inline function and inline variable declarations. Important symbols: `inline int f();`, `extern inline int n;`, and `use = f() + n`. Dependencies/integration: definition tracking plus use-site notes. Risks/study notes: `extern inline int n` is an error, not a warning, which is the key distinction here.

## `sources/llvm-project/clang/test/CXX/basic/basic.link/p1.cpp`
Purpose: multi-file module syntax/semantic test for global module fragments, module declarations, and private module fragments. Important symbols/configuration: split-file generated `.cppm` variants such as `M.cppm`, `NoGlobalFrag.cppm`, `ExportFrags.cppm`. Dependencies/integration: C++20 modules parser and semantic rules around where `module;`, `export module`, and `module :private` may appear. Risks/study notes: dense error matrix; each split fragment isolates one ordering violation.

## `sources/llvm-project/clang/test/CXX/basic/basic.link/p10-ex2.cpp`
Purpose: module ownership/linkage example showing conflicts between global-module declarations and module-attached declarations across interface import. Important symbols: `decls.h`, module `M`, `f/g/h/k`, `useM.cpp`. Dependencies/integration: reduced and full module interface builds, plus cross-module redeclaration diagnostics. Risks/study notes: `export using ::f` is specifically tested as exporting without redeclaring.

## `sources/llvm-project/clang/test/CXX/basic/basic.link/p2.cpp`
Purpose: checks that private module fragments are forbidden in module implementation units. Important symbols: interface `export module M; module :private;` and implementation `module M; module :private;`. Dependencies/integration: modules parser/semantic enforcement with split-file harness. Risks/study notes: tiny but precise rule test with a suggested fix-it note.

## `sources/llvm-project/clang/test/CXX/basic/basic.link/p3.cpp`
Purpose: validates parsing contexts for `module` and `import` as keywords versus ordinary identifiers after a module declaration. Important symbols: structs named `import`/`module`, module `m`, invalid `module y = {}`, namespace/local misuse cases. Dependencies/integration: C++20 module grammar, top-level restrictions, and contextual keyword handling. Risks/study notes: this is primarily a parser disambiguation test.

## `sources/llvm-project/clang/test/CXX/basic/basic.link/p6.cpp`
Purpose: tests linkage of block-scope `extern` declarations against visible enclosing declarations. Important symbols: `same_entity`, `same_entity_2`, `different_entities`, functions `get1/get2/get3`, `static_assert`s. Dependencies/integration: constexpr evaluation plus linkage lookup semantics. Risks/study notes: one branch is marked FIXME around DR426, so expected behavior may intentionally not match strict standard wording yet.

## `sources/llvm-project/clang/test/CXX/basic/basic.link/p7.cpp`
Purpose: exercises namespace-scope redeclaration/linkage rules for names first declared within block scope. Important symbols: namespace `X::q`, `Test1/2/3/4/5`, local `extern` declarations and returned function pointers. Dependencies/integration: Sema lookup/linkage reconciliation and friend/local declaration behavior. Risks/study notes: several cases rely on function identity across separate local declarations, making it a useful regression set for entity merging.

## `sources/llvm-project/clang/test/CXX/basic/basic.link/p8.cpp`
Purpose: linkage/no-linkage diagnostics for types with anonymous, lambda, internal, and inline-variable-related linkage properties. Important symbols: `Linkage1/2`, `NoLinkage1/2/3`, `VisibleNoLinkage1/2/3`, `internal_linkage`, `not_defined`, `defined_after_use`, template `A<T>`. Dependencies/integration: ODR/linkage analysis, pedantic diagnostics, and inline variable definition tracking. Risks/study notes: mixes hard errors and ISO-required warnings; careful reading is needed because “visible no linkage” cases are warnings, not immediate errors.

## `sources/llvm-project/clang/test/CXX/basic/basic.link/p9.cpp`
Purpose: minimal incomplete test for conflicting external-linkage names of different entity kinds. Important symbols: namespace `N` and local declaration `int N();`. Dependencies/integration: parser/Sema redefinition diagnostics. Risks/study notes: comment explicitly says coverage is incomplete.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-associated-namespaces-classes.cpp`
Purpose: broad ADL conformance test enumerating associated namespaces/classes for many argument categories. Important symbols: many namespaces (`adl_fundamental_type`, `adl_class_type`, `adl_class_template_specialization_type`, etc.), local types, lambdas, enums, pointers, arrays, function types, member pointers, overload sets. Dependencies/integration: pure Sema lookup behavior across modern C++ rules and CWG notes. Risks/study notes: this is a study file more than a single regression; comments explain the rule each subcase targets.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-inline-namespace.cpp`
Purpose: ADL test for inline-namespace expansion rules. Important symbols: `test1::L::M::N::O::S` and `test2::L::S` with `f1`..`f4`. Dependencies/integration: lookup must include enclosing namespaces of inline namespaces and inline children of associated namespaces. Risks/study notes: contrasts “type declared inside inline namespace chain” with “type declared in enclosing namespace containing inline namespaces.”

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-template-id.cpp`
Purpose: validates ADL for function calls involving template-id argument types and overloaded function pointers. Important symbols: `N1::X`, `N2::Y<T>`, `N1::f`, global overload set `g`, and `N1::h`. Dependencies/integration: Sema ADL across template specialization arguments. Risks/study notes: intentionally `expected-no-diagnostics`; a compact positive-only sanity test.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2.cpp`
Purpose: general ADL behavior test for operators, ordinary functions, typedef/using non-contribution, transparent contexts, and special cases like `__builtin_va_list`. Important symbols: namespaces `N`, `M`, `O`, `P`, `test5`..`test8`, plus operator/function calls on associated types. Dependencies/integration: unqualified lookup + ADL resolution and ambiguity diagnostics. Risks/study notes: mixes positive and negative cases; comments capture historical bugs and portability edge cases.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p3.cpp`
Purpose: tests cases where ADL is suppressed by ordinary lookup finding a member, block-scope function, or non-function declaration. Important symbols: namespaces `test0`, `test_adl_suppression_by_*`, local `extern void f(char)`, member `void f()`, function pointer `f`. Dependencies/integration: Sema rule “if X contains certain declarations, ADL set Y is empty.” Risks/study notes: a good complement to positive ADL tests because it focuses on suppression conditions.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p4-friend-in-reachable-class.cpp`
Purpose: modules-focused ADL test ensuring friend operators declared in a reachable class definition are found after import. Important symbols: module interface exporting `A` with friend `operator+`, and `Use.cpp` calling `a + b`. Dependencies/integration: C++20 modules reachability combined with ADL friend visibility. Risks/study notes: reduced-module-interface coverage is included, so the rule must survive interface reduction.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p4.cpp`
Purpose: ADL friend visibility and associated-namespace lookup rules, plus ignoring using-directives and non-function names. Important symbols: namespaces `A/B/C/D/Test`, `test_using_directives`, `test_friend1/2`, `test_other_names`. Dependencies/integration: lookup semantics for associated namespaces/classes and hidden friends. Risks/study notes: comments are essentially the standard bullets turned into cases, making this a useful reference test.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p5-ex2.cpp`
Purpose: module-sensitive ADL example where associated namespaces exist in imported modules but visibility/reachability still constrains candidate selection. Important symbols: modules `M`, `N`, `Q`, namespace `R::X`, `S::f`, template `apply`, local `S::Z`. Dependencies/integration: ADL across modules, template instantiation context, and internal-linkage rejection. Risks/study notes: good example that “associated namespace” is not enough if the declaration is from the wrong module or has internal linkage.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.classref/p1-cxx11.cpp`
Purpose: C++11-specific member-access template-id lookup tests. Important symbols: global `set` template, `Value::set`, `rdar9915664::A/B/C/D`, `PR11856::Foo/Foo2`. Dependencies/integration: class member access parsing where `<` may start template args and inherited/member lookup interacts with outer scope. Risks/study notes: mostly positive in C++11 mode; contrasts with stricter C++98 behavior in the non-`-cxx11` sibling.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.classref/p1.cpp`
Purpose: main class-member-access template-id lookup test across C++98/C++11. Important symbols: same `set`, `Value`, `rdar9915664`, `PR11856`, plus typo-correction case `LookupWithID`. Dependencies/integration: parser/Sema disambiguation between template-id and `<` operator, ambiguity warnings in older standards, and member typo correction. Risks/study notes: standards-version behavior differs materially; the test intentionally encodes that.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.classref/p3.cpp`
Purpose: destructor-name lookup test when explicit destructor calls use names also found in surrounding scopes. Important symbols: global `A`, nested `C::A`, `C::f`, local `struct X` shadowing global `X`. Dependencies/integration: explicit destructor call lookup rules from core issues 305 and 414. Risks/study notes: positive-only, but targets a subtle area where type lookup differs from ordinary name lookup.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.classref/p4-cxx11.cpp`
Purpose: positive C++11 test that qualified member calls like `b->X::f()` resolve `X` from the object type rather than outer typedefs. Important symbols: `A`, `B`, `C`, `D`, typedef `X`, functions `g` and `h`. Dependencies/integration: qualified member access lookup with class typedefs. Risks/study notes: tiny regression for a specific lookup priority rule.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.elab/p2.cpp`
Purpose: tests elaborated-type-specifier lookup when non-tag names, templates, or typedefs shadow tags. Important symbols: `test0::A`, inner namespaces `i0`..`i4`, `struct A a;` uses. Dependencies/integration: Sema lookup for `struct A` versus typedef/template/function/object names, including the special `typedef struct A A;` case. Risks/study notes: comments note a deliberate special-case in `SemaDecl.cpp`.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.elab/templateid.cpp`
Purpose: ensures elaborated type specifiers with `simple-template-id` parse, but follow ordinary entity-kind rules rather than tag lookup magic. Important symbols: global `template<class> class Ident`, namespace `A` function template `Ident`, declarations `class Ident<int>`. Dependencies/integration: parser acceptance plus semantic rejection when the referred entity is a function template or wrong tag kind. Risks/study notes: concise parser/semantic boundary test.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.qual/basic.lookup.qual.general/p2.cpp`
Purpose: qualified lookup and member access error diagnostics with incomplete types and wrong nested-name specifiers. Important symbols: `A`, forward-declared `B`, function `f(A*, B*)`. Dependencies/integration: Sema checks for qualified member access into complete/incomplete object types. Risks/study notes: simple diagnostic surface, useful for ensuring correct error selection order.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.qual/class.qual/p2.cpp`
Purpose: extensive test for qualified lookup involving constructor names, dependent contexts, out-of-line definitions, inheriting constructors, and injected-class-name confusion. Important symbols: `X0`, template `X1<T>`, many malformed out-of-line defs, `InhCtor` namespace, dependent-template cases. Dependencies/integration: parser and Sema handling of constructor-name lookup in qualified-id contexts across standards. Risks/study notes: one of the densest lookup tests here; many diagnostics are recovery-oriented rather than pure conformance.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.qual/namespace.qual/p2.cpp`
Purpose: tests qualified namespace lookup with `using namespace`, ambiguities, overload sets, conversions, and inline namespaces. Important symbols: namespaces `Ints`, `Floats`, `Numbers`, `Numbers2`, `inline_ns`. Dependencies/integration: namespace member lookup and overload resolution after namespace qualification. Risks/study notes: inline namespace ambiguity cases at the end are especially easy to overlook.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.qual/namespace.qual/p3.cpp`
Purpose: positive test showing transitive namespace qualification through `using namespace` and direct `using` declarations. Important symbols: `Root`, `A`, `B`, `AB`, `C`, `AC`, `test`, `test2`. Dependencies/integration: namespace-qualified lookup resolution only. Risks/study notes: compact control case for the more negative namespace-qualified tests.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.qual/namespace.qual/p4.cpp`
Purpose: positive test for cyclic `using namespace` relationships across namespaces. Important symbols: namespaces `A`, `B`, `C`, vars `a/b/c`, and `test`. Dependencies/integration: qualified namespace lookup in presence of cycles. Risks/study notes: simple regression guard against infinite recursion or missed imports.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.qual/namespace.qual/p5.cpp`
Purpose: namespace-qualified lookup ambiguity and hiding test across tags, objects, and overloads. Important symbols: `A::x/y/z`, `B::x/y/z`, namespace `AB`, `test`. Dependencies/integration: entity-kind filtering and hiding rules under qualified namespace lookup. Risks/study notes: demonstrates that a hidden type can still block value lookup diagnostics in a specific way.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.qual/p6-0x.cpp`
Purpose: C++11 positive test for pseudo-destructor lookup through qualified names and typedefs. Important symbols: `C::I`, typedefs `I1/I2`, `A`, typedef `AB`, functions `f` and `main`. Dependencies/integration: parser/Sema pseudo-destructor resolution. Risks/study notes: same semantic core as the C++98 sibling but isolated for C++11 mode.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.qual/p6.cpp`
Purpose: C++98/C++03 positive test for qualified pseudo-destructor syntax. Important symbols: same as the `p6-0x.cpp` file. Dependencies/integration: baseline language-mode coverage. Risks/study notes: useful paired comparison for standards compatibility.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.udir/p1.cpp`
Purpose: tests that namespace lookup in `using namespace` and namespace-alias declarations only considers namespaces, not same-named structs/functions/vars. Important symbols: `ns0::ns1/ns2/ns3`, global `struct ns1`, `void ns2()`, `int ns3`, aliases `test3`..`test5`. Dependencies/integration: parser/Sema namespace-name resolution. Risks/study notes: concise positive test for contextual namespace lookup.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.unqual/p11.cpp`
Purpose: verifies default arguments cannot reference function parameters, while template non-type defaults can reference earlier template parameters. Important symbols: `f0(int a, int b = a)`, template `A<int a, int b = a>`. Dependencies/integration: unqualified lookup in default-argument contexts. Risks/study notes: tiny standard-rule regression.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.unqual/p12.cpp`
Purpose: positive test that unnamed-namespace enumerator `E0` does not conflict with global object `E0` of class type in lookup for the enum definition. Important symbols: `struct S`, global `S E0`, anonymous enum `{ E0 = 1, E1 = E0 + 1 }`. Dependencies/integration: unqualified lookup/scoping for enumerators. Risks/study notes: very small scoping edge case.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.unqual/p13.cpp`
Purpose: positive test for static data member definition using an unqualified prior member name. Important symbols: `S::f0`, `S::f1`, definition `int S::f1 = f0;`. Dependencies/integration: lookup after class-scope qualification in out-of-class member definitions. Risks/study notes: simple but canonical lookup rule.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.unqual/p14.cpp`
Purpose: tests lookup context for out-of-namespace variable/member definitions and some operator lookup in namespace member definitions. Important symbols: namespaces `N`, `M`, `M2`, `Other`, class `Bar`, typedef `YFloat`, operator- overloads, `other_foo()`. Dependencies/integration: unqualified lookup as if the definition were inside the namespace/class being defined. Risks/study notes: mixes several contexts, including `extern "C"` nesting, making it a useful breadth test.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.unqual/p15.cpp`
Purpose: tests name lookup in function-try-block handlers for constructors and local class methods. Important symbols: class `C`, ctor `C::C(int a, int b) try ... catch(int a)`, local `struct S::g()`. Dependencies/integration: parameter scope versus handler scope and visibility of variables from try body. Risks/study notes: `c` being unavailable in the catch is the key negative case.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.unqual/p3.cpp`
Purpose: tests when ADL should not rescue an identifier that already resolves to a typedef or non-template declaration, plus C++20 template-id extension behavior. Important symbols: typedef `fn`, namespaces `N0`, `N1`, `std_example`, `AnnexD_example`. Dependencies/integration: unqualified lookup precedence over ADL and template-id parsing after non-template names. Risks/study notes: standards-version checks around `g<N::A>` are important here.

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.unqual/p7.cpp`
Purpose: tests unqualified lookup in base-specifier lists and injected-class-name handling. Important symbols: `test0::A::B/C`, `test1::A/B/C`, `test2::foo/bar`. Dependencies/integration: parser/Sema lookup while parsing inheritance clauses. Risks/study notes: `foo : bar<foo>` intentionally diagnoses missing template arguments because the injected-class-name must not be used there.

## `sources/llvm-project/clang/test/CXX/basic/basic.namespace/basic.namespace.general/Inputs/p2.h`
Purpose: helper header defining nested namespaces `foo::bar`. Important symbols: include guard `P2_H`. Dependencies/integration: intended as shared input for other namespace tests. Risks/study notes: no behavior on its own; only a stable fixture.


