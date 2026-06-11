## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-array-recipes-CtorDtor.cpp`
Purpose: CIR/FileCheck regression for OpenACC `private` lowering on fixed-size arrays of a non-trivial element type. It verifies that privatization recipes both allocate storage and emit constructor/destructor walks for sliced and full-array privatization across 1D, 2D, and 3D arrays.

Important symbols/configuration: `CtorDtor` declares user-provided ctor/copy-ctor/dtor, forcing non-trivial initialization and teardown; `do_things<T>(unsigned A, unsigned B)` instantiates `T OneArr[5]`, `T TwoArr[5][5]`, `T ThreeArr[5][5][5]`; the `// RUN:` line drives `clang_cc1 -fopenacc -emit-cir -fclangir` and pipes to `FileCheck`; recipe names encode bound-count and type mangling such as `@privatization__Bcnt1__ZTSA5_8CtorDtor`.

Dependencies/integration role: depends on OpenACC parsing/lowering, CIR ops (`cir.alloca`, `cir.ptr_stride`, `cir.for`, `cir.do`, `cir.call`), ACC ops (`acc.private.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`, `acc.yield`), and Itanium-mangled ctor/dtor entrypoints `_ZN8CtorDtorC1Ev` / `_ZN8CtorDtorD1Ev`. It exercises the compiler’s recipe builder, not runtime behavior.

Risks: this is structurally brittle by design. Small CIR canonicalization changes, loop-shape rewrites, alignment changes, naming tweaks, or different array-flattening choices will break checks. The test also assumes reverse destruction order for partial/full privatization and distinct behavior between bounded sections and full arrays.

Study notes: bounded slices use explicit nested `cir.for` loops over `acc.data_bounds_ty` lower/upper bounds; full arrays are flattened when profitable (`bitcast` to `[25]` or `[125]`) and initialized/destroyed with pointer-walk `cir.do` loops; partial 3D cases like `ThreeArr[B][B]` show mixed behavior where outer dimensions iterate by bounds while innermost fixed arrays use a flat element walk.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-array-recipes-NoOps.cpp`
Purpose: same OpenACC array-privatization coverage as the previous file, but for a type with an implicit, trivial-looking default constructor and no destructor. It checks that CIR still emits constructor calls for initialization, but no destroy section.

Important symbols/configuration: `struct NoOps { int i = 0; };` makes default initialization observable through an implicit constructor; `do_things<T>` repeats `OneArr`, `TwoArr`, and `ThreeArr` cases; checks target recipe names like `@privatization__ZTSA5_5NoOps` and bounded variants `Bcnt1/2/3`.

Dependencies/integration role: uses the same CIR/ACC lowering pipeline as the CtorDtor test, but specifically validates semantic classification of `NoOps` as needing construction only. The checked callee `_ZN5NoOpsC1Ev` is marked `nothrow`, and there are no destructor checks.

Risks: easy place for regressions in triviality analysis. If CIR starts treating aggregate/member-initializer-only types as memset-initializable, this test will fail. It is also sensitive to whether implicit constructors are materialized as explicit `cir.call`s or folded away.

Study notes: bounded recipes still generate nested lower/upper-bound loops and per-element ctor calls; full-array cases flatten multidimensional arrays via `bitcast` plus linear pointer walks; absence of any `destroy` block is the key semantic distinction from the `CtorDtor` file.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-array-recipes-int.cpp`
Purpose: regression test for the trivial-element baseline. It verifies that OpenACC `private` recipes for scalar `int` arrays only allocate privatized storage and do not emit constructor/destructor logic, even for bounded multidimensional slices.

Important symbols/configuration: `do_things<int>(A, B)` instantiates 1D/2D/3D arrays and applies the same `#pragma acc parallel private(...)` patterns; checked recipes include `@privatization__ZTSA5_i`, `@privatization__ZTSA5_A5_i`, and `@privatization__ZTSA5_A5_A5_i`.

Dependencies/integration role: this is the control case for the OpenACC-to-CIR recipe generator. It validates that the lowering path recognizes trivially-initializable/trivially-destructible element types and emits only `cir.alloca` plus `acc.yield`, regardless of bound count.

Risks: any future policy change that zero-initializes or otherwise touches private trivial storage would invalidate these checks. The test is intentionally minimal, so it will not catch correctness bugs in dynamic bound math beyond presence/absence of loops.

Study notes: bounded-section recipes still record `Bcnt1/2/3` in the privatization symbol, but the body is intentionally empty apart from allocation; full-array recipes differ mainly in alignment (`4` for bounded allocas, `16` for full-array allocas in current output).

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-array-recipes-CtorDtor.cpp`
Purpose: extensive regression coverage for OpenACC privatization of pointer-shaped data with non-trivial pointee type `CtorDtor`. It checks how CIR synthesizes backing storage for pointee graphs, wires pointer levels together, and emits ctor/dtor walks for bounded slices over pointers, arrays-of-pointers, and pointers-to-arrays.

Important symbols/configuration: `CtorDtor` again forces explicit ctor/dtor calls; `do_things<T>` covers `T *OnePtr`, `T **TwoPtr`, `T ***ThreePtr`, `T *ArrayOfPtr[5]`, `using TArrayTy = T[5]; TArrayTy *PtrToArrays;`, `T **ArrayOfPtrPtr[5]`, `TArrayTy **PtrPtrToArray;`, and `using PtrTArrayTy = T*[5]; PtrTArrayTy *PtrArrayPtr;`. Recipe names encode both bound depth and type shape, for example `ZTSP8CtorDtor`, `ZTSPA5_8CtorDtor`, `ZTSA5_PP8CtorDtor`.

Dependencies/integration role: this is a shape/lowering stress test for CIR OpenACC privatization. It depends on dynamic-size `cir.alloca`, bound extraction from `acc.data_bounds_ty`, pointer arithmetic with `cir.mul` and `cir.ptr_stride`, array decay/bitcast behavior, and ctor/dtor calls into `_ZN8CtorDtorC1Ev` / `_ZN8CtorDtorD1Ev`. It verifies how the compiler constructs transient pointee storage and pointer tables before element initialization.

Risks: highest brittleness in the group. The checks lock down exact staging of intermediate allocas, byte-size computations (`4`, `8`, `20`, `40`), pointer-tree assembly order, and nested loop structure. Any refactor in CIR’s representation of pointer privatization, allocation sizing, or decay/load placement will likely require broad test updates. The file also contains many similar patterns, so copy/paste mistakes in checks would be hard to spot.

Study notes: a recurring pattern is “allocate pointer container, allocate backing storage for next level, populate pointer slots, then run bounded ctor loops over ultimate `CtorDtor` elements”; full `private(ptr)` cases only allocate the top-level pointer object, while bounded `ptr[A:B]` and deeper sections synthesize dynamic backing storage; pointer-to-array and array-of-pointer cases demonstrate two different decomposition strategies depending on whether the fixed-size array is at the pointee level or the object level.
