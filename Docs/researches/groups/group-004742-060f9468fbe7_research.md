## `sources/libabigail/tests/data/Makefile.am`
Large Automake fixture manifest for libabigail tests: `EXTRA_DIST` enumerates source snippets, prebuilt `.o/.so/.abi/.xml` artifacts, suppression files, headers, tar/rpm/deb packages, and BTF/CTF/DWARF inputs. Its integration role is packaging test data into the distribution; the main risks are manual drift, duplicated entries, and hidden coupling between test drivers and specific binary/debug-format fixtures.

## `sources/libabigail/tests/data/test-abicompat/libtest11-fn-changed.xml`
ABIXML corpus-group fixture describing two shared libraries, one exporting `first_func`, `second_func`, and `foo`’s constructor ABI, the other exporting `_Z3fooP2S0`. Dependencies are recorded explicitly via `<elf-needed>` and undefined symbol lists; this is used to drive `abicompat`/ABIXML-based compatibility checks without rereading ELF/DWARF. Study note: it preserves mangled names, weak aliases, source locations, and type hashes, so tests can distinguish symbol-surface changes from type-layout changes.

## `sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/0/test-diff-ptr-to-void-ptr-fn-v0.c`
Old-side C provider fixture where `foo(int,char,VOID_PTR)` takes `void*` via typedef. It has no logic; its role is to establish the original ABI spelling through a typedef alias. Risk/study point: tools must normalize typedefs but still treat `void*` distinctly from function-pointer types.

## `sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/1/test-diff-ptr-to-void-ptr-fn-v1.c`
New-side provider variant where the third parameter becomes `PTR_TO_FN`, i.e. `void (*)(...)`. This isolates a pointer-kind change while keeping the rest of the signature stable. Risk: `NULL` may still compile at call sites, but the ABI and type semantics are different.

## `sources/libabigail/tests/data/test-abicompat/test-diff-ptr-to-void-ptr/test-diff-ptr-to-void-ptr-app.c`
Consumer app compiled against the old declaration `foo(int,char,void*)` and calling it with `NULL`. Integration-wise it supplies the application side for `abicompat`; the key dependency is only the imported `foo` symbol. Study note: this is a good minimal case for “source-compatible call, ABI-incompatible callee type”.

## `sources/libabigail/tests/data/test-abicompat/test0-fn-changed-app.cc`
C++ consumer for the `libapp` fixture: it allocates `S0`/`S1`, calls `fun0`/`fun1`, then destroys the objects. Important symbols are the imported factory/destructor functions and opaque forward-declared structs from the header. Risk: the app only sees incomplete types, so compatibility hinges on function contracts and pointee/reference layout assumptions in the provider.

## `sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp-v0.cc`
Old provider library defining `libapp::{S0,S1,S2,S3}`, factories/destructors, and `fun0`..`fun3`. Integration role is the baseline ABI for function and type-change compatibility tests. Study note: all structs are single-`int` layouts, so v1 can introduce layout growth and symbol removal cleanly.

## `sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp-v1.cc`
New provider variant grows `S0`..`S3`, reorders `fun0` before factories, and comments out `fun2`/`fun3` so those exports disappear. It still preserves the consumer-used `create_*`, `destroy`, `fun0`, and `fun1` surface. Risk: even when referenced signatures stay textually identical, changed pointee/reference layouts still matter for ABI consumers.

## `sources/libabigail/tests/data/test-abicompat/test0-fn-changed-libapp.h`
Shared public header declaring opaque `S0`..`S3` and exported factory/destructor/function APIs. It is central to the test because it hides layouts from the app while exposing parameter/reference categories. Study note: `fun2` and `fun3` make symbol-removal visible even though the app does not call them.

## `sources/libabigail/tests/data/test-abicompat/test1-fn-removed-app.cc`
Minimal consumer importing `fun1` and `fun2` and invoking both. Its only purpose is to force an executable dependency on functions later removed from the provider. Risk/study point: there is no header indirection, so compatibility analysis is purely symbol-based.

## `sources/libabigail/tests/data/test-abicompat/test1-fn-removed-v0.cc`
Old library exporting `fun1`, `fun2`, and extra `fun3`. It is the baseline for a removed-function test. Study note: all bodies are empty, so only symbol presence matters.

## `sources/libabigail/tests/data/test-abicompat/test1-fn-removed-v1.cc`
New library exporting only `fun1`. Integration role is the incompatible counterpart for the app that still needs `fun2`. Risk is straightforward unresolved-symbol breakage; compile comments also show this fixture is intentionally minimal and not focused on runtime behavior.

## `sources/libabigail/tests/data/test-abicompat/test10/test10-app-with-undefined-symbols.cc`
Consumer app instantiating `some_type` and calling its accessor methods, leaving those member-function symbols undefined until link/load against the provider library. It depends on the v0-style header contract. Study note: this targets C++ method ABI, not free-function ABI.

## `sources/libabigail/tests/data/test-abicompat/test10/test10-with-exported-symbols.cc`
Baseline provider implementing `some_type` accessors with value returns: `int get_first_member()` and `char get_second_member()`. The exported symbols encode the original C++ member-function ABI. Risk/study point: this pairs with a header-defined object layout, so return-type changes are isolated from field layout changes.

## `sources/libabigail/tests/data/test-abicompat/test10/test10-with-exported-symbols.h`
Baseline public C++ class for test10, exposing getter/setter APIs and storing `int` plus `char` members. This header defines both call signatures and object layout seen by consumers. Study note: default member initializers make construction simple but are not the focus; exported accessor signatures are.

## `sources/libabigail/tests/data/test-abicompat/test10/test10-with-incompatible-exported-symbols.cc`
Incompatible provider implementation changing getter return types to pointers: `int*` and `char*`. Integration role is to preserve names/concepts while changing ABI-relevant function types. Risk: consumer code built against value-returning accessors cannot safely bind to these symbols.

## `sources/libabigail/tests/data/test-abicompat/test10/test10-with-incompatible-exported-symbols.h`
New public header for the incompatible provider, mirroring the pointer-returning accessors. Its object layout stays the same, which isolates the test to exported method signatures. Study note: this is a clean “same class, same fields, changed member-function ABI” case.

## `sources/libabigail/tests/data/test-abicompat/test11-fn-changed-app.xml`
ABIXML snapshot of an executable that imports `_Z10first_funcv` and `_Z11second_funcR3foo` from `libtest-0.so`. Its important data is the consumer-side type graph for `foo`, plus the imported function declarations. Integration role: drive application-vs-library compatibility checking from XML alone.

## `sources/libabigail/tests/data/test-abicompat/test2-var-removed-app.cc`
Tiny consumer referencing external `global_var1` and returning it. It exists to make variable removal observable from an application ABI perspective. Risk/study point: unlike function fixtures, this exercises data-symbol dependencies.

## `sources/libabigail/tests/data/test-abicompat/test2-var-removed-v0.cc`
Old shared library exporting four globals of mixed integer widths. Integration role is the baseline data-symbol provider. Study note: the extra globals let tests distinguish removal of a referenced variable from unrelated retained variables.

## `sources/libabigail/tests/data/test-abicompat/test2-var-removed-v1.cc`
New provider retaining only `global_var0` and `global_var3`; `global_var1` and `global_var2` disappear. This directly breaks the app’s imported variable. Risk is hard compatibility failure even though some global surface remains.

## `sources/libabigail/tests/data/test-abicompat/test3-fn-removed-app.cc`
Consumer importing versioned-looking functions `fun0` and `fun1` as ordinary externs and calling both. Integration role is to validate symbol-version compatibility through an executable dependency. Study note: no header or types are involved, only linker-visible function symbols.

## `sources/libabigail/tests/data/test-abicompat/test3-fn-removed-v0.cc`
Baseline provider using inline `asm(".symver ...")` to map internal implementations to exported versioned symbols `fun0@@VERSION_1.0` and `fun1@@VERSION_1.0`, plus extra `fun3`. This is a symbol-versioning fixture rather than a type-layout fixture. Risk/study point: version-script behavior and `.symver` syntax are toolchain-sensitive.

## `sources/libabigail/tests/data/test-abicompat/test3-fn-removed-v1.cc`
New versioned provider keeps `fun0@@VERSION_1.0` but moves `fun1` to `@@VERSION_2.0`. That makes the symbol name effectively incompatible for consumers expecting the default `VERSION_1.0` export. Study note: this isolates symbol-version drift from implementation drift.

## `sources/libabigail/tests/data/test-abicompat/test4-soname-changed-app.cc`
Minimal executable calling `func0` from the test4 library. Its only integration role is to depend on the provider by SONAME/export. Risk/study point: the compile comment typo (`bg++`) is incidental; the interesting part is that the app itself is unchanged across SONAME variants.

## `sources/libabigail/tests/data/test-abicompat/test4-soname-changed-v0.cc`
Old provider exporting `func0` and built with SONAME `libtest4-soname-changed.so.0`. This establishes the baseline shared-object identity. Study note: there is no type complexity; the SONAME is the compatibility signal.

## `sources/libabigail/tests/data/test-abicompat/test4-soname-changed-v1.cc`
New provider changes SONAME to `.so.1` and adds `func1` while keeping `func0`. Integration role is to show that added symbols do not negate a SONAME-level incompatibility signal. Risk: consumers linked against the old SONAME may fail even if required exports still exist.

## `sources/libabigail/tests/data/test-abicompat/test5-fn-changed-app.cc`
C++ app using `S0`, `S1`, `bar`, and `foo` from the v0 header. It exercises both pointer-parameter and return-value paths through the changed structs. Study note: unlike test0, the app sees full struct definitions, so layout changes are part of the consumer compile-time contract.

## `sources/libabigail/tests/data/test-abicompat/test5-fn-changed-libapp-v0.cc`
Baseline provider implementing `S0`/`S1` constructors and `bar`/`foo` with the original layouts. Integration role is old-side library ABI. Risk/study point: constructor definitions make C++ object ABI visible in addition to free functions.

## `sources/libabigail/tests/data/test-abicompat/test5-fn-changed-libapp-v0.h`
Old public header defining `S0{int}` and `S1{int,unsigned char}` plus `bar(S0*)` and `foo(S1*)`. This is the full consumer-visible contract. Study note: both struct layout and function parameter pointee types are meant to drift in v1.

## `sources/libabigail/tests/data/test-abicompat/test5-fn-changed-libapp-v1.cc`
New provider flips the layouts: `S0` gains `char m1`, `S1` loses `m1`, while `bar`/`foo` signatures stay textually stable. Integration role is to test whether ABI tooling catches type changes behind unchanged symbol names. Risk: source compatibility is weaker than binary compatibility here because callers may embed these structs.

## `sources/libabigail/tests/data/test-abicompat/test5-fn-changed-libapp-v1.h`
Updated public header reflecting the new `S0`/`S1` layouts. Dependencies and symbols stay the same, but the ABI surface shifts through struct size/alignment changes. Study note: it is a clean header-level complement to the provider change.

## `sources/libabigail/tests/data/test-abicompat/test6-undefined-var.cc`
Consumer-side shared object that imports global pointers `bar` and `foo`, treats them as `S0*`/`S1*`, and dereferences member `m0`. It depends on the v0 header layout and on data-symbol resolution rather than function calls. Risk: pointee layout drift can break binaries even when the exported variable types stay spelled the same.

## `sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v0.cc`
Old provider defining constructors and exporting global pointers `bar` and `foo` initialized to `0`. Its role is the baseline variable ABI counterpart to test6’s consumer. Study note: the globals’ own representation is stable pointer-sized data; the interesting change is in the pointed-to types.

## `sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v0.h`
Baseline header defining `S0`, `S1`, and `extern S0* bar; extern S1* foo;`. It establishes both data-symbol types and pointee layouts. Risk/study point: changing `S0`/`S1` without changing the globals’ declarations is still ABI-relevant.

## `sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v1.cc`
New provider variant grows `S0` and shrinks `S1` while exporting the same globals. Integration role is to trigger compatibility analysis for changed variable types through altered pointee definitions. Risk: null initialization hides runtime effects, so this is primarily a static ABI test.

## `sources/libabigail/tests/data/test-abicompat/test6-var-changed-libapp-v1.h`
Updated header reflecting changed layouts for `S0` and `S1` while preserving `bar`/`foo` declarations. This isolates type drift from symbol-surface drift. Study note: it mirrors test5 but for exported variables rather than function parameters.

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-app.c`
C consumer using `add(float,float)` and `print(struct Student)` from the v0 header, with optional BTF build instructions. Integration role is to feed both DWARF and BTF-based compatibility tests. Risk: `print` passes `struct Student` by value, so struct-size changes matter directly.

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v0.c`
Baseline C provider implementing `float add(float,float)` and `print(const struct Student)`. Important dependency is the shared header; runtime dependency is `stdio` for `printf`. Study note: this old ABI combines scalar return and by-value struct passing.

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v0.h`
Old public header defining `struct Student { int usn; char *name; }`, `float add`, and `void print(const struct Student)`. It is the consumer contract for both normal and BTF-annotated builds. Risk: both function signature and struct layout are altered in v1.

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v1.c`
New provider changes `add` to return `int` and extends `struct Student` with `float percentage`, while `print` formats the larger by-value struct. Integration role is a compound ABI change fixture across return type and aggregate calling convention. Risk: this is incompatible on multiple axes simultaneously.

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v1.h`
Updated header matching the new provider: `int add(float,float)` and a larger `struct Student`. This makes the test usable for header-based and BTF-based consumers alike. Study note: by-value aggregate ABI changes are especially architecture-sensitive.

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-app.c`
Small C app zero-initializing `struct S` and calling `foo(struct S*)` through the v0 header. Integration role is to observe struct-pointee layout drift through a stable function name/signature. Risk: the consumer knows `sizeof(S)`, so header drift matters.

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v0.c`
Baseline provider implementing `foo` to return `s->m0` from the old one-field struct. This is a minimal old-side ABI baseline. Study note: logic is intentionally trivial so only layout/signature changes dominate.

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v0.h`
Old header defining `struct S { int m0; }` and `foo(struct S*)`. It fixes the consumer’s compile-time view of the pointee layout. Risk: v1 adds a trailing field, changing size/alignment while keeping the function prototype textually identical.

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v1.c`
New provider implementation now reads `m0 + m1` from a grown struct. Integration role is to make the extra field semantically observable, not just structurally present. Risk: old callers may pass a smaller object than the new callee expects.

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v1.h`
Updated header where `struct S` gains `char m1` but `foo(struct S*)` stays unchanged. This is a pure pointee-layout ABI change. Study note: the new field is small, so padding/alignment effects are part of the test.

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-app.cc`
C++ app constructing `S` and calling `foo(S&)` using the v0 header. It is the reference-parameter counterpart to test8’s pointer case. Risk: references preserve the exact object ABI expectations of the caller.

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v0.cc`
Old provider returning `s.m0` from `foo(S&)`. This is the baseline C++ reference ABI. Study note: nothing else is exported, so any incompatibility stems from `S`’s layout.

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v0.h`
Old header defining `S{int m0;}` with an inline default constructor plus `foo(S&)`. It exposes full object layout to the consumer. Risk: v1 adds a second member but keeps the same reference signature.

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v1.cc`
New provider now returns `s.m0 + s.m1`, assuming the larger struct. Integration role is the incompatible companion to the old consumer/header. Study note: like test8, it turns a structural change into a directly accessed field.

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v1.h`
Updated header where `S` gains `char m1` and initializes it in the constructor. Function surface is unchanged, so the ABI change is carried by the referenced type. Risk: C++ object layout and padding make this more than a cosmetic header edit.

## `sources/libabigail/tests/data/test-abidb/abidb2client.c`
Tiny client importing `foobar(float)` and printing its integer result. Integration role is to compare a consumer against good/bad provider ABIs in database-oriented tests. Risk: argument type mismatches are easy to diagnose here because the contract is single-function and scalar-only.

## `sources/libabigail/tests/data/test-abidb/abidb2so.c`
Baseline provider implementing `int foobar(float)`. This is the “good” library ABI for `abidb2client.c`. Study note: the repeated prototype and definition make the signature explicit in debug info and symbol data.

## `sources/libabigail/tests/data/test-abidb/abidb2soBAD.c`
Incompatible provider changing `foobar`’s parameter from `float` to `char`. Integration role is the negative control for ABI database comparison. Risk: same symbol name, materially different calling convention and semantics.

## `sources/libabigail/tests/data/test-abidb/test-no-debug-info.cc`
Minimal C++ TU with `struct S{int m0=0;}` and `fun(S&)`. This is likely used as a no-/low-debug-info fixture where only limited type info is available. Study note: the ABI surface is intentionally tiny so fallback readers can be evaluated cleanly.

## `sources/libabigail/tests/data/test-abidiff-exit/PR28505-test-v0.c`
Old C fixture exporting `char* chop(char*)`. It isolates pointer target-type compatibility. Risk/study point: v1 changes both parameter and return from `char*` to `void*`, which may be source-tolerable but ABI-significant.

## `sources/libabigail/tests/data/test-abidiff-exit/PR28505-test-v1.c`
New variant exporting `void* chop(void*)`. Integration role is testing whether `abidiff` classifies pointer generalization correctly. Risk: even if callers cast freely, symbol type information changed on both input and output sides.

## `sources/libabigail/tests/data/test-abidiff-exit/PR30048-test-2-v0.cc`
Large declarator-stress fixture defining `struct amusement` with arrays, pointers, function pointers, pointer-to-array returns, and qualifier-heavy counterparts, plus matching global functions `M`..`p`. It exists to exercise diffing of nested declarator shapes. Risk/study point: parser correctness and qualifier normalization matter more than runtime semantics.

## `sources/libabigail/tests/data/test-abidiff-exit/PR30048-test-2-v1.cc`
Collapsed counterpart where all `amusement` members and helper functions are plain `int`-typed scalars/functions. This creates maximal contrast against the complex declarators in v0. Study note: useful for checking report readability when many independently complex leaf types simplify at once.

## `sources/libabigail/tests/data/test-abidiff-exit/PR30048-test-v0.c`
Baseline C fixture with `struct S` holding function pointers whose parameter types differ only by qualifier placement on `int*`. It targets subtle qualifier handling in function pointer types. Risk: `restrict`/`const` on pointed-to vs pointer object are easy to mis-normalize.

## `sources/libabigail/tests/data/test-abidiff-exit/PR30048-test-v1.c`
Reduced variant keeping only `f06` and `f07`, i.e. a subset of the original function-pointer members. Integration role is to test deletions in a qualifier-sensitive aggregate. Study note: changes are structural rather than algorithmic, so the report should focus on missing members.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31377/flex/include/rte_pipeline.h`
DPDK pipeline public header snapshot used in an ABI diff exit test; it declares opaque `rte_pipeline`, table/port stats structs, action enums, handler typedefs, and the full pipeline management API. Key visible ABI detail is `struct rte_pipeline_table_entry` ending with C99 flexible array member `uint8_t action_data[]`. Integration role: “flex” side of a header-only comparison; risk is that changing FAM spelling can affect source compatibility and debug-type rendering even if layout is unchanged.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31377/reference/include/rte_pipeline.h`
Reference snapshot of the same DPDK API, with the notable difference that `action_data` is spelled as GNU zero-length array `__extension__ uint8_t action_data[0]`. Everything else in the visible ABI is effectively identical. Study note: this pair is a precise source-level regression test for FAM-vs-zero-length-array treatment.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test1-v0.cc`
Baseline inheritance-regression fixture where `type` directly owns `int m0; char m1;` and `foo(type&)` returns `m1`. Integration role is old-side layout for a “should not regress” comparison. Risk/study point: v1 moves these members into a base class without changing their order.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test1-v1.cc`
Refactored variant introducing `base{int m0; char m1;}` and making `type : public base`. The exported function still reads `m1` through `type&`. Study note: this checks whether inheritance refactoring with preserved effective layout is reported sensibly.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test2-v0.cc`
Same baseline shape as test1-v0: direct data members in `type`, returned via `foo(type&)`. It exists to contrast with a base-class refactor that also adds a member. Risk: old layout is simple and tightly packed.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test2-v1.cc`
New variant adds `char m2` to `base` before deriving `type`. Integration role is a non-regression/changed-layout case for inherited storage growth. Study note: the original `m1` still exists, but the class extent and base layout change.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test3-v0.cc`
Another direct-member baseline identical in shape to test1/test2 old versions. It provides a clean comparison point for a base class that grows with a differently aligned member. Risk/study point: alignment behavior becomes important in the new variant.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test3-v1.cc`
Derived-class variant whose `base` adds `float m2`. This changes alignment and padding more strongly than the `char` addition in test2. Study note: useful for verifying that inheritance-induced layout shifts are not underreported.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test4-v0.cc`
Baseline with `type{int m0; char m1;}` and `foo(type&)` returning `m1`. It is the old side for a more disruptive inheritance rewrite. Risk: original layout is small and flat.

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test4-v1.cc`
New variant splits storage into `base{int m0; float m2;}` and derived `type{char m3;}`, with `foo` now returning `m0`. Integration role is a strong behavior/layout change case. Study note: even though the symbol name is stable, both the accessed member and class organization differ.

## `sources/libabigail/tests/data/test-abidiff-exit/PR33055/Makefile`
Self-contained build script generating `old-lib.so` and `new-lib.so` from one source via `-DNEW_VERSION`, then comparing them with `abidiff`. Important config is `CXXFLAGS=-g -fPIC` and shared linking through `LDFLAGS`. Risk/study point: this fixture encodes the comparison workflow itself, so macro-controlled ABI drift is explicit and reproducible.

## `sources/libabigail/tests/data/test-abidiff-exit/PR33055/file.cpp`
Single-source C++ ABI fixture where `NEW_VERSION` adds pure virtual `Interface::someNewMethod()` and a corresponding `PublicImplementation::someNewMethod()`. Dependencies are only the compiler and the macro from the Makefile. Integration role: test vtable/interface growth and pImpl-adjacent ABI effects from adding virtual API.

## `sources/libabigail/tests/data/test-abidiff-exit/btf/test0-v0.c`
Baseline BTF fixture defining enums, a union `u_type`, a struct `foo_type` with qualified pointers/arrays, function `fn0(const foo_type*)`, and global array `foos`. It is built with `-gbtf` to validate BTF-based ABI reading. Risk/study point: qualifiers, enum membership, and union member choices are all part of the intended diff surface.

## `sources/libabigail/tests/data/test-abidiff-exit/btf/test0-v1.c`
New BTF variant adds enum values, adds `char *m2` to `u_type`, changes `foo_type::m0` from `const int*` to `int*`, and changes `fn0` to `int fn0(foo_type*, int)`. Integration role is a multi-axis BTF diff case spanning type qualifiers, union growth, and function ABI. Risk: BTF consumers must not lose qualifier or enum detail.

## `sources/libabigail/tests/data/test-abidiff-exit/incompatible-changes/1/test-1-v0.cc`
Baseline object-return fixture with `struct S0{int m0; char m1;}` and `S0 fun0()`. Returning aggregates by value makes layout directly ABI-relevant. Study note: this is a clean old-side case for inserted-leading-member incompatibility.

## `sources/libabigail/tests/data/test-abidiff-exit/incompatible-changes/1/test-1-v1.cc`
New version inserts `int inserted` before existing `S0` members while keeping `fun0()` unchanged textually. Integration role is an obvious incompatible-by-value return change. Risk: leading insertions perturb offsets, size, and calling convention details.

## `sources/libabigail/tests/data/test-abidiff-exit/non-del-anon-dm/non-regr/test0-v0.c`
Baseline C struct with anonymous subobjects: an outer `type` contains `m0`, an anonymous struct with anonymous unions plus `m1`, and trailing `float m2`; `foo(type*)` uses it. Integration role is a reference for anonymous-data-member normalization. Study note: access paths exist through anonymous layers, which diff logic must preserve.

## `sources/libabigail/tests/data/test-abidiff-exit/non-del-anon-dm/non-regr/test0-v1.c`
Refactored variant wraps the entire previous layout in an additional anonymous struct member, preserving visible field access. This targets a non-regression around “deleted anonymous data member” detection. Risk: readers that key too hard on nesting shape may report a false deletion/addition.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr1-v0.cc`
Baseline pointer-to-data-member fixture with `int S::* pm = &S::m`. It encodes member type and owning class into the ABI-visible type of `pm`. Study note: pointer-to-member encodings are C++ ABI-specific and need dedicated coverage.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr1-v1.cc`
New variant changes the member type to `char`, so `pm` becomes `char S::*`. Integration role is testing pointer-to-member type change without changing owner class identity. Risk: same member name does not imply same member-pointer ABI.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr2-v0.cc`
Baseline fixture with `int S::* pm`. It exists only to compare owner-type identity changes in v1. Study note: member type is kept stable across the pair.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr2-v1.cc`
Variant changes the owner from `S` to `T`, producing `int T::* pm`. This isolates class-identity changes in pointer-to-member ABI. Risk: same underlying field type is insufficient for compatibility.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr3-v0.cc`
Baseline `auto pm = &S::m` lets the compiler deduce `int S::*`. Its purpose is to ensure inferred types are still represented correctly by ABI tooling. Study note: there is no explicit type spelling to rely on in debug info.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr3-v1.cc`
New deduced pointer-to-member becomes `signed char U::*` by switching both owner and member type. Integration role is a stronger inferred-type regression case. Risk: tooling must compare deduced canonical types, not source spelling.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr4-v0.cc`
Baseline pointer-to-member selecting `&S::m0` from `struct S{int m0; double m1;}`. It establishes owner and one specific member offset/type. Study note: both members coexist, so v1 can switch target within the same class.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr4-v1.cc`
Variant changes `pm` to `&S::m1`, keeping the owner class constant but changing target member type and offset. This tests whether member selection itself is surfaced in diffs. Risk: same owner does not make pointer-to-member interchangeable.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr5-v0.cc`
Baseline with `auto pm = &S::m0` where `S` has two `int` members. This isolates member-offset identity when types are equal. Study note: unlike test4, only the selected member changes across the pair.

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr5-v1.cc`
Variant switches to `&S::m1` while the member type remains `int`. Integration role is testing whether offset/field identity differences are caught even when the pointed-to type is unchanged. Risk: simplistic type-only comparison would miss this.

## `sources/libabigail/tests/data/test-abidiff-exit/qualifier-typedef-array-v0.c`
Baseline qualifier-normalization fixture layering typedefs `A`..`H` over `void *[7]`, then embedding them in `struct S`. It probes how qualifiers propagate through array typedef chains. Risk/study point: `restrict` and array-qualified typedef semantics are subtle and compiler-sensitive.

## `sources/libabigail/tests/data/test-abidiff-exit/qualifier-typedef-array-v1.c`
New variant rewrites `struct S` fields to apply `const`/`volatile`/`restrict` explicitly at each typedef layer, with comments marking intended equivalence or change. Integration role is a normalization test against the typedef-heavy baseline. Study note: many fields should canonicalize the same, while selected ones should not.

## `sources/libabigail/tests/data/test-abidiff-exit/replace-dm-with-compatible-anon-dm-1-v0.c`
Baseline C fixture with `struct user_type { int member; }` and `function(user_type*)`. It serves as the simple pre-kABI form. Risk: later anonymous-union wrapping should be treated as compatible only if member access/layout are preserved.

## `sources/libabigail/tests/data/test-abidiff-exit/replace-dm-with-compatible-anon-dm-1-v1.c`
Variant replaces `member` with an anonymous union containing both `replaced_member` and hidden substruct field `member`. Integration role is a compatibility heuristic test inspired by kernel kABI patterns. Study note: the visible legacy field survives behind an anonymous wrapper, so pure structural diffing may overreport.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR28316-v0.cc`
Baseline enum fixture with enumerators `v0`..`v2` and `foo(E)`. It isolates enum member set in a function parameter type. Risk/study point: enum extension can be benign or noteworthy depending on policy.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR28316-v1.cc`
New variant adds enumerator `v3` to `E` while keeping `foo(E)` unchanged. Integration role is to test exit-code/report policy for enum growth. Study note: only the enum definition changes.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR29144-v0.cc`
Baseline multiple-inheritance layout fixture with `D : A, B, C` and global variable `order`. Important symbols are the class definitions and instantiated global. Risk: base-class order affects object layout even without methods.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR29144-v1.cc`
Variant reorders bases to `D : B, A, C` while keeping member `d` and global `order`. Integration role is to ensure base-subobject ordering differences are caught. Study note: this is a pure layout-order change.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR30034/reference/include/rte_log.h`
Reference DPDK logging header snapshot declaring log-level macros, dynamic log registration APIs, stream accessors, and logging macros like `RTE_LOG`/`RTE_LOG_DP`. Integration role is the “reference package” header side of a package-split ABI test. In the visible prompt it is textually identical to the split copy, so any ABI difference for the broader test likely comes from binaries/package composition rather than this header.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR30034/split/include/rte_log.h`
Split-package copy of the same DPDK logging header. Important symbols/configuration match the reference version exactly in the prompt. Study note: its presence shows the test covers package-layout changes where headers may remain stable while libraries/artifacts differ.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR32902/test-PR32902-1.v0.c`
Baseline padded-union fixture with `struct s1` containing `uint64_t m0` and union `m1` whose active struct has two `uint32_t` fields but is padded to 32 bytes. It tests hidden-compatible-growth scenarios inside reserved space. Risk: anonymous struct-in-union member growth can be misclassified if padding is ignored.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR32902/test-PR32902-1.v1.c`
Variant adds `uint64_t added_e2` and `uint32_t added_e3` to the anonymous struct inside the padded union while keeping `pad[32]`. Integration role is to see whether additions within reserved union footprint are treated specially. Study note: total outer storage can remain constant despite richer logical fields.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR32902/test-PR32902-2.v0.c`
Same baseline as case 1, reused for a zero-length-array style change. It anchors another reserved-space compatibility experiment. Risk: identical baseline means the interpretation of the new member kind is the variable under test.

## `sources/libabigail/tests/data/test-abidiff-exit/test-PR32902/test-PR32902-2.v1.c`
Variant adds `uint64_t added_e2[0]` inside the anonymous struct, again within the union padded to 32 bytes. This targets GNU-extension zero-length-array handling in reserved regions. Study note: compatibility heuristics must distinguish placeholder growth from true size expansion.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v0.c`
Baseline reserved-array fixture with `C0` ending in `char rh_kabi_reserved1[50]` and compact `C1`. Integration role is to test “allow type array” suppression/compatibility rules for inserted members consuming reserved bytes. Risk: the reserved-name convention is policy-driven rather than language-driven.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v1.c`
Variant consumes reserved tail space correctly by inserting `int inserted` and shrinking `rh_kabi_reserved1` to 46 bytes; `C1` also gains `int m2`. Study note: `C0` is the likely “allowed” change, while `C1` provides an unrelated disallowed change to keep reports honest.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v2.c`
Variant inserts `wrongly_inserted` before `m1`, leaving reserved bytes untouched. Integration role is to show that not all additions near reserved arrays are acceptable. Risk: member position, not just aggregate size, matters.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-array-v3.c`
Variant inserts `correctly_inserted` after `m1` and shrinks the reserved array accordingly. This is another “allowed” shape, contrasting with v2’s illegal insertion point. Study note: the report should separate reservation-consumption from unrelated `C1` growth.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v0.c`
Baseline reserved-region fixture using five `unsigned rh_kabi_reservedN` slots instead of a byte array. `C1` is the unchanged companion type. Integration role is to test region-based reservation consumption heuristics.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v1.c`
Variant replaces `rh_kabi_reserved1` with `correctly_inserted` and also grows `C1` with `wrongly_inserted`. It represents a simple “consume one reserved slot” case plus a deliberately bad side change. Study note: only the reserved-region mutation should be suppressible.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v2.c`
Variant inserts `incorrectly_inserted` before `m1`, then keeps reserved slots starting at `reserved2`. This violates the intended reserved-region policy because the insertion is not confined to reserved space. Risk: total type size alone is not a sufficient compatibility signal.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v3.c`
Variant adds `incorrectly_inserted` after `m1` but retains all reserved fields, effectively increasing the structure rather than consuming reserved slots. Integration role is another negative case. Study note: reserved members must be consumed/replaced, not simply accompanied.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v4.c`
Variant consumes multiple reserved slots with `correctly_inserted1/2/3` while preserving one remaining reserved field. This is a more complex positive case for region-based allowance. Risk: diff logic needs to understand multi-slot replacement, not just one-to-one substitution.

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v5.c`
Variant starts from the v4-like consumption pattern but appends `incorrectly_inserted` after the remaining reserved region. Integration role is mixed allowed-plus-disallowed behavior. Study note: good suppression logic must not hide the trailing illegal growth.

## `sources/libabigail/tests/data/test-abidiff-exit/test-anon-types-v0.c`
Baseline anonymous-type fixture compiled with `-fno-eliminate-unused-debug-types`, defining unnamed union/struct/enum objects plus `fun()`. Its purpose is to ensure readers/differs preserve anonymous type identity and content even when types are otherwise unused. Risk: anonymous entities with repeated field names are hard to match deterministically.

## `sources/libabigail/tests/data/test-abidiff-exit/test-anon-types-v1.c`
New variant changes anonymous union/struct shapes and the anonymous enum member set, while dropping the second anonymous union/struct pair from v0. Integration role is to stress anonymous-type matching under content churn. Study note: because there are no names, ordering and lexical context are the main anchors.

## `sources/libabigail/tests/data/test-abidiff-exit/test-anonymous-enums-change-v0.c`
Baseline file with several anonymous enums, some bound to variables (`v0`,`v1`,`v2`) and some standalone. It is compiled with debug-type retention to test matching of anonymous enums across reordering/content changes. Risk: multiple unnamed enums in one TU are easy to confuse.

## `sources/libabigail/tests/data/test-abidiff-exit/test-anonymous-enums-change-v1.c`
Variant adds/removes anonymous enums and changes enumerator counts while preserving some variable-bound enums. Integration role is to validate stable matching of anonymous enum types under insertion/deletion. Study note: the extra standalone enum makes positional matching especially tricky.

## `sources/libabigail/tests/data/test-abidiff-exit/test-changed-var-1-v0.cc`
Baseline global-variable fixture exporting `v0` of `S0{int,char}` and `v1` of `S1{char,int}`. Integration role is to test changed variable type reporting rather than symbol removal. Risk: both member order and aggregate padding are part of the ABI.

## `sources/libabigail/tests/data/test-abidiff-exit/test-changed-var-1-v1.cc`
Variant changes `S0` by inserting `long long added_member` and changes `S1::m1` from `int` to `unsigned int`, while keeping global names `v0` and `v1`. Study note: this creates two independent global-type changes in one TU. Risk: signedness-only changes can be easy to underreport.

## `sources/libabigail/tests/data/test-abidiff-exit/test-decl-enum-v0.c`
Baseline declaration/definition swap fixture: `embodied_enum` is forward-declared only, while `disembodied_enum` is defined with enumerator `X`; both appear behind pointers in `reg1`/`reg2`. Integration role is to test enum completeness changes through pointer types. Study note: pointerness prevents direct size use, so the completeness transition itself is the target.

## `sources/libabigail/tests/data/test-abidiff-exit/test-decl-enum-v1.c`
Variant defines `embodied_enum { Y }` and leaves `disembodied_enum` forward-declared only. This inverts the completeness state of both enums while keeping function signatures textually similar. Risk: diff logic must distinguish declaration-vs-definition changes even through pointers.

## `sources/libabigail/tests/data/test-abidiff-exit/test-decl-struct-v0.c`
Baseline struct completeness fixture: `embodied` is opaque, `disembodied` is defined with `int x`, and both appear as pointer parameters. Integration role is the struct analogue of `test-decl-enum-*`. Study note: no object instances exist, so type completeness is the only semantic change.

## `sources/libabigail/tests/data/test-abidiff-exit/test-decl-struct-v1.c`
Variant defines `embodied { int y; }` and makes `disembodied` opaque. This flips the completeness relationship while preserving function forms. Risk: debug/type readers must not collapse opaque and complete struct types just because pointer signatures are unchanged.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes1-v0.c`
Baseline enum-change fixture with `enum foo { E1_O, E1_1 }` and a same-named function `foo()`. It exists to test enumerator additions in C with explicit debug retention. Study note: the function name matching the enum tag is legal and slightly stressy for tools.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes1-v1.c`
Variant adds `E1_2` to `enum foo` while keeping `foo()` unchanged. Integration role is the simplest enum-growth case. Risk: report policy may differ between harmless extension and incompatible semantic shift.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes2-v0.cc`
Baseline C++ enum fixture with enumerators `FIRST_E`..`FIFTH_E` and `foo()` returning `E`. It is designed for pure enumerator renaming. Study note: explicit numeric assignments stabilize values across the rename in v1.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes2-v1.cc`
Variant renames all enumerators to `FIRST_ENUMERATOR`..`FIFTH_ENUMERATOR` but preserves values. Integration role is to separate name churn from numeric churn. Risk: ABI tools need a policy on whether enumerator names are ABI-significant.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes3-v0.cc`
Baseline enum used for an add-and-rename scenario in v1. Important symbols are the enum `E` and function `foo()`. Study note: all values are explicit and contiguous.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes3-v1.cc`
Variant renames existing enumerators and adds `SIXTH_ENUMERATOR` plus `LAST_ENUMERATOR`. Integration role is mixed rename/addition reporting. Risk: added sentinel-like members can affect policy differently than regular additions.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes4-v0.cc`
Baseline with `LAST_ENUMERATOR` already present after `SIXTH_ENUMERATOR`. It serves as the old side for inserting another enumerator before the sentinel. Study note: sentinel positioning is the interesting part.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes4-v1.cc`
Variant inserts `SEVENTH_ENUMERATOR = 6` before `LAST_ENUMERATOR`. Integration role is to test sentinel movement without deleting the sentinel. Risk: even if numeric values remain coherent, symbolic ordering changes.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes5-v0.cc`
Baseline with a fuller enumerator set ending in `LAST_ENUMERATOR`. It anchors a removal scenario in v1. Study note: extra middle enumerators make deletion nontrivial.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes5-v1.cc`
Variant removes `SIXTH_ENUMERATOR` and `SEVENTH_ENUMERATOR`, leaving `LAST_ENUMERATOR` after `FIFTH_ENUMERATOR`. Integration role is enumerator removal with sentinel retention. Risk: deletions may break consumers relying on symbolic values.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes6-v0.cc`
Baseline identical in shape to test5-v0 but used for a different endpoint. It sets up a case where the sentinel itself disappears. Study note: explicit value assignments still stabilize the remaining members.

## `sources/libabigail/tests/data/test-abidiff-exit/test-enumerator-changes6-v1.cc`
Variant removes `LAST_ENUMERATOR` and keeps only the numbered members through `SEVENTH_ENUMERATOR`. Integration role is testing deletion of a sentinel-like enumerator. Risk: such removals can be semantically important even if no underlying integral layout changes.

## `sources/libabigail/tests/data/test-abidiff-exit/test-fam1-v0.c`
Baseline flexible-array-member fixture with `struct foo { int member0; char pad[]; }` and `foo(struct foo*)`. It is intended for suppression/compatibility logic around FAM growth. Study note: `pad[]` is a true flexible array member.

## `sources/libabigail/tests/data/test-abidiff-exit/test-fam1-v1.c`
Variant inserts `char member1` before the flexible array member. Integration role is to test whether additions before a true FAM can be specially handled. Risk: such changes may be source-allowed in kABI policies but are still real layout changes.

## `sources/libabigail/tests/data/test-abidiff-exit/test-fam2-v0.c`
Baseline similar to fam1 but using fixed `char pad[10]`, not a flexible array member. This anchors a negative control for suppression logic. Study note: same visual pattern, different C semantics.

## `sources/libabigail/tests/data/test-abidiff-exit/test-fam2-v1.c`
Variant inserts `member1` before the fixed array. Integration role is to show that FAM-specific suppression must not apply to ordinary arrays. Risk: naive pattern matching on field names like `pad` would be wrong.

## `sources/libabigail/tests/data/test-abidiff-exit/test-fun-param-v0.c`
Baseline fixture with `struct ops` containing function pointers `foo`, `bind_class(void*,unsigned int,unsigned long)`, and `bar`. Integration role is testing diffs inside nested function-pointer members. Study note: only one callback signature changes in v1.

## `sources/libabigail/tests/data/test-abidiff-exit/test-fun-param-v1.c`
Variant extends `bind_class` with two extra parameters. This isolates a nested function-type ABI change while keeping the containing struct and surrounding callbacks stable. Risk: tooling must report the change on the member function type, not as a generic struct mismatch only.

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-a/header-a-v0.h`
Public header A declaring opaque/public typedef chains and function-pointer typedefs, then APIs `foo` and `bar`. It depends on types from header B (`second_public_struct_pointer_type`, `second_opaque_struct_pointer_type`) already being visible, so include order is significant. Study note: that cross-header dependency is intentional because the test exercises redundant diff paths through typedefs and function params.

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-a/header-a-v1.h`
Header A v1 is textually identical to v0 in the prompt. Its role is to keep one side stable while header B and the C implementation change. Risk/study point: unchanged text does not mean unchanged effective ABI if depended-on typedef targets change in another header.

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-b/header-b-v0.h`
Header B v0 defines `second_opaque_struct_pointer_type`, `second_public_struct_pointer_type`, and `struct second_public_struct { int m1; }`. It provides the missing typedefs required by header A. Study note: this is the actual source of one of `bar`’s parameter-type layouts.

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-b/header-b-v1.h`
Header B v1 grows `second_public_struct` with `char m2`. Integration role is to induce a change that propagates indirectly through header A’s typedefs and function declarations. Risk: tools need to avoid duplicate/redundant reporting along those indirect paths.

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/test-headers-dir-v0.c`
Baseline implementation including header B then A, defining the opaque structs and functions `foo`/`bar`. Its important role is making the cross-header typedef graph concrete in debug info. Study note: include order is part of the fixture contract because header A relies on B’s names.

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/test-headers-dir-v1.c`
Variant grows `opaque_struct` and `second_opaque_struct`, and includes the v1 headers where `second_public_struct` also grows. Integration role is a “weird redundant path” diff test spanning include dirs, typedefs, and function parameters. Risk: multiple related type changes can produce noisy duplicate reports if graph deduplication is weak.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-cxx-members-v0.cc`
Baseline C++ leaf-report fixture with `ops` containing changed/deleted vars and virtuals in the old version, plus `reg(ops&)` to force the type into ABI output. It exists to compare against a leaf-only report in v1. Study note: copying `ops instantiate = x;` ensures the class is materially used.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-cxx-members-v1.cc`
Variant changes `changed_var`/`changed_fn` from `int` to `long`, replaces deleted members with added ones at different offsets, and keeps `reg(ops&)`. Integration role is to validate concise `--leaf-changes-only` reporting for C++ class members and virtuals. Risk: vtable and data-member changes must both remain visible without redundant class-level noise.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-fun-type-v0.cc`
Baseline leaf-report fixture where `struct ops` owns callback `void (*munge)(int)`. It is intentionally tiny so the changed function type is the only interesting leaf in v1. Study note: `register_ops` forces the struct into the ABI.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-fun-type-v1.cc`
Variant changes the callback to `char (*munge)(long,bool)`. Integration role is to ensure a local function-pointer type change is reported as a leaf change to `ops`. Risk: tooling should not collapse it into an unhelpful generic “struct changed” message.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-more-v0.cc`
Baseline leaf-change fixture exporting deleted/changed vars and functions plus a pointer to a `changed` struct. It provides old-side state for mixed direct and indirect ABI changes. Study note: `indirectly_changed_*` are meant to test whether dependent-type changes are handled distinctly from local signature/type changes.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-more-v1.cc`
Variant changes `changed::foo` and several globals/functions from `int` to `long`, removes some symbols, and adds `added_var`/`added_fun`. Integration role is broad coverage for leaf-only reporting of additions, removals, direct changes, and indirect changes. Risk: noisy reports are easy here if redundancy filtering is weak.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-peeling-v0.cc`
Baseline fixture covering pointers, arrays, references, and multidimensional globals across `ops1`..`ops5` and `var6`. It is designed to test “peeling” of wrapper types in leaf-only mode. Study note: the variety of indirections makes it good for checking what counts as a local vs non-local change.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-peeling-v1.cc`
Variant changes pointer depth, array element type size, lvalue ref to rvalue ref, pointer to reference, and triple-pointer depth; `var6` flips array dimensions. Integration role is to probe leaf-only reporting for wrapped types and a known TODO on multidimensional arrays. Risk: some of these are semantically local but challenging to classify consistently.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-redundant-v0.c`
Baseline C fixture with two structs and four functions taking them by value or pointer. It sets up a leaf-only mode test where changed functions should still get full reports. Study note: the old struct names differ from the new ones, which helps test redundancy handling.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-redundant-v1.c`
Variant renames/redefines the structs (`stn1`,`stn2`) and changes their layouts, while keeping four corresponding functions. Integration role is to verify that `--leaf-changes-only` implies redundancy handling but still reports each function completely. Risk: overzealous deduplication could hide relevant function-level context.

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-stats-v0.cc`
Baseline stats/reporting fixture exporting `changed_var` and `changed_fun()`. It is intentionally minimal, likely to compare with an unseen changed counterpart for leaf-change statistics. Study note: only two ABI entities exist, so counts and categorization should be unambiguous.
