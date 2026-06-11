## `sources/libabigail/tests/data/test-abidiff/test-crc-2.xml`
XML ABI fixture for CRC/modversions handling. It models one kernel module corpus with ELF symbol CRCs for exported functions/variables plus a very large DWARF-derived type graph rooted in `__this_module`, `module`, and related Linux kernel structs; integration role is exercising `abidiff` parsing of `crc=` attributes and mixed symbol/type correlation via `elf-symbol-id`. Risk/study note: most content is generated ABI state, so the signal is the small exported-symbol set and the presence of CRC-bearing symbol records, not the bulk kernel type inventory.

## `sources/libabigail/tests/data/test-abidiff/test-empty-corpus-0.xml`
Minimal empty `abi-corpus-group` fixture. It contains a self-closing `abi-corpus` with only `path='vmlinux'` and architecture metadata, so its role is verifying that an entirely empty corpus is accepted and normalized. Study note: compare with the next two files because they encode the same semantic emptiness with different XML spellings.

## `sources/libabigail/tests/data/test-abidiff/test-empty-corpus-1.xml`
Equivalent empty-corpus fixture using explicit open/close tags. Important configuration is the same `elf-arm-aarch64` architecture and empty `abi-corpus`; integration role is parser tolerance for syntactic variants of empty corpora. Risk: any behavioral difference versus `test-empty-corpus-0.xml` would indicate XML-shape sensitivity instead of semantic parsing.

## `sources/libabigail/tests/data/test-abidiff/test-empty-corpus-2.xml`
Third spelling of an empty corpus, with whitespace content between the tags. Purpose is whitespace/empty-node robustness in corpus-group parsing. Study note: these three files together are a normalization test rather than an ABI-content test.

## `sources/libabigail/tests/data/test-abidiff/test-namespace-0.xml`
Namespace attribute fixture for ELF variable symbols. It defines four globals `v1`..`v4` with namespace states unset, `this`, `that`, and explicit empty string, mapped to matching `var-decl`s in one C89 `abi-instr`; integration role is testing how namespace metadata participates in symbol comparison. Risk/study note: `namespace=''` and missing `namespace` are intentionally distinct surface forms.

## `sources/libabigail/tests/data/test-abidiff/test-namespace-1.xml`
Companion namespace fixture with the namespace assignments permuted across `v1`..`v4`. It keeps the same declarations and types, so the intended delta is symbol namespace metadata only. Study note: useful for isolating whether `abidiff` reports namespace moves independently of type/size/name sameness.

## `sources/libabigail/tests/data/test-alt-dwarf-file/test0-common.cc`
Shared-library source for alternate DWARF/dwz testing. It defines `S::S()`, `S::get_m0()`, and `S::get_m1()` from `test0.h`; build comments show it must become `libtest0-common.so` and later participate in `dwz` common-debug generation. Integration role: split class implementation across DSOs so libabigail must follow externalized debug info.

## `sources/libabigail/tests/data/test-alt-dwarf-file/test0.cc`
Second DSO source in the alternate-DWARF fixture. It defines global `S global_s`, `S::get_m2()`, `foo(S&)`, and `bar()`, and the header comments encode the crucial `dwz -m ...` plus build-id symlink workflow. Risk/study note: ABI interest is modest, but the debug packaging/build-id indirection is the whole test.

## `sources/libabigail/tests/data/test-alt-dwarf-file/test0.h`
Public type definition for the alternate-DWARF test. `struct S` has fields `m0`, `m1`, `m2` and three getters plus a constructor; both DSOs depend on it. Integration role: stable shared ABI surface whose member-function definitions are intentionally split across files/debug containers.

## `sources/libabigail/tests/data/test-annotate/test-anonymous-members-0.cc`
Anonymous-member annotation fixture. `struct S` contains three anonymous structs, three anonymous enums bound to named members `e1`..`e3`, and two anonymous unions; `foo(S&)` exists only to force debug emission. Risk/study note: the key behavior is naming/annotation of anonymous aggregates, not runtime semantics.

## `sources/libabigail/tests/data/test-diff-dwarf/test-23-diff-arch-v0.cc`
Cross-architecture DWARF diff baseline. It exports only `foo()` and the comments require building both 32-bit and 64-bit shared objects from the same source. Integration role: ensure architecture changes alone are understood as context for ABI comparison.

## `sources/libabigail/tests/data/test-diff-dwarf/test0-v0.cc`
Baseline C++ class-layout/vtable-ish fixture. It defines base classes `B0S0`, `B0S1`, derived classes `S0`, `S1`, and entry point `foo(S0&, S1*)`; ABI-relevant pieces are data members, inheritance, and member accessibility. Study note: compare with `test0-v1.cc` for added base member, access change, and new accessor.

## `sources/libabigail/tests/data/test-diff-dwarf/test0-v1.cc`
Variant of the previous fixture. `B0S0` gains `unsigned m2`, `S0::m0` becomes `protected`, and public `get_member0()` is added while `foo(S0&, S1*)` remains. Integration role: exercise class layout change plus additional method without changing top-level function signatures.

## `sources/libabigail/tests/data/test-diff-dwarf/test1-v0.cc`
Small struct-layout baseline. `struct S` has `char m0; int m1;` and `foo(S&)` forces type emission. Study note: field order and padding are the ABI payload here.

## `sources/libabigail/tests/data/test-diff-dwarf/test1-v1.cc`
Variant adding `unsigned m01` between `m0` and `m1`. Purpose is inserted-member detection and consequent size/offset drift. Risk: this is a classic ABI break despite unchanged consumer signature `foo(S&)`.

## `sources/libabigail/tests/data/test-diff-dwarf/test10-v0.cc`
Array/pointer-member baseline. `struct S` contains `int m0[5][3]` and `int *m1[10]`; `foo(S&)` anchors the type. Study note: both array extents and pointed-to type matter.

## `sources/libabigail/tests/data/test-diff-dwarf/test10-v1.cc`
Variant changes `m0` to `[5][4]` and `m1` element type to `char*`. Integration role: simultaneous multi-dimensional array extent and pointee-type change. Risk: useful for testing that libabigail reports both independently.

## `sources/libabigail/tests/data/test-diff-dwarf/test11-v0.cc`
Baseline for nested array extent comparison. `struct S` has `m0[5][3]` and `m1[6][4]`; `foo(S&)` only preserves DWARF. Study note: both members are value arrays, so extents contribute directly to object layout.

## `sources/libabigail/tests/data/test-diff-dwarf/test11-v1.cc`
Variant grows first dimensions/inner extents to `m0[6][3]` and `m1[6][5]`. Purpose is element-count and total-size change reporting on multiple array members. Risk: off-by-one extent handling is what this probes.

## `sources/libabigail/tests/data/test-diff-dwarf/test12-v0.c`
Symbol-versioning baseline shared object. `_foo1` and `_foo2` are real implementations, with `.symver` attaching `foo@VERSION_1.0` and default `foo@@VERSION_2.0`; linker version script is required by comments. Integration role: compare symbol-version sets, not C types.

## `sources/libabigail/tests/data/test-diff-dwarf/test12-v1.c`
Versioned-symbol variant. `foo@VERSION_2.0` is no longer default and a new default `foo@@VERSION_3.0` appears via `_foo3(int,int)`. Study note: this mixes symbol-version graph changes with an actual function type addition.

## `sources/libabigail/tests/data/test-diff-dwarf/test13-v0.cc`
Baseline scalar-layout fixture. `struct S` has `int`, `char`, `unsigned`, `unsigned char` members and `foo(S&)`. Integration role: compare primitive-type changes while field count stays fixed.

## `sources/libabigail/tests/data/test-diff-dwarf/test13-v1.cc`
Variant changes member types from `int` to `unsigned` and from `unsigned` to `long long`. Risk/study note: same member names but widened/signedness-changed basic types should surface as hard ABI differences.

## `sources/libabigail/tests/data/test-diff-dwarf/test14-inline-v0.cc`
Inlining-behavior baseline. `foo()` is out-of-line and comments require `-O0` so `bar()` calls a non-inlined function. Integration role: verify that optimization-induced inline differences do not mislead ABI comparison.

## `sources/libabigail/tests/data/test-diff-dwarf/test14-inline-v1.cc`
Optimized counterpart to the previous file. Same source-level API, but comments require `-O2` so `foo()` is likely inlined into `bar()`. Study note: semantic sameness with different DWARF/codegen is the point.

## `sources/libabigail/tests/data/test-diff-dwarf/test15-enum-v0.cc`
Enum baseline. Typedef `E` has enumerators `v0`..`v2` and `foo(E)` consumes it. Integration role: minimal enum-domain comparison.

## `sources/libabigail/tests/data/test-diff-dwarf/test15-enum-v1.cc`
Enum-growth variant. `E` adds `v3`..`v5` with unchanged consumer signature. Risk: tests whether enumerator-set extension is reported distinctly from underlying-type changes.

## `sources/libabigail/tests/data/test-diff-dwarf/test16-syms-only-v0.cc`
No-debug-info symbol-only baseline. It exports just `foo()` and comments explicitly omit DWARF. Integration role: exercise fallback symbol-table diffing.

## `sources/libabigail/tests/data/test-diff-dwarf/test16-syms-only-v1.cc`
Symbol-only variant adding `bar()`. Study note: without debug info, only exported symbol addition is available for comparison.

## `sources/libabigail/tests/data/test-diff-dwarf/test17-non-refed-syms-v0.cc`
Baseline with debug info but a single referenced function symbol `foo()`. Integration role: compare against a version that adds a symbol absent from DWARF references.

## `sources/libabigail/tests/data/test-diff-dwarf/test17-non-refed-syms-v1.cc`
Adds assembler-defined global function `bar` with no debug-info reference. Purpose is non-referenced symbol handling: symbol table says it exists, DWARF does not. Risk: tools can accidentally drop or misclassify such symbols.

## `sources/libabigail/tests/data/test-diff-dwarf/test18-alias-sym-v0.cc`
Shared-library baseline for alias-symbol tests. It exports only `foo()`. Integration role: compare against added versioned alias symbols.

## `sources/libabigail/tests/data/test-diff-dwarf/test18-alias-sym-v1.cc`
Alias/versioning variant. It keeps `foo()`, attaches `foo_alias@VERSION_1.0` via `.symver`, declares `foo_another_alias` as a GCC alias of `_Z3foov`, and adds `bar()`. Study note: this is a symbol-graph test more than a type test.

## `sources/libabigail/tests/data/test-diff-dwarf/test19-soname-v0.cc`
SONAME baseline with single `func0()`. Comment uses `-Wl,--soname,libtest19-soname-0`, making ELF metadata part of the fixture. Integration role: soname change plus symbol-set baseline.

## `sources/libabigail/tests/data/test-diff-dwarf/test19-soname-v1.cc`
Variant changes SONAME to `libtest19-soname-1` and adds `func1()`. Risk/study note: combines metadata and API surface changes, useful for checking report layering.

## `sources/libabigail/tests/data/test-diff-dwarf/test2-v0.cc`
Function-signature baseline. It defines `foo(int, char)`. Integration role: compare with typedef-only spelling changes.

## `sources/libabigail/tests/data/test-diff-dwarf/test2-v1.cc`
Typedef-spelled equivalent of the previous signature using `Int` and `Char`. Study note: intended as a no-op ABI change; any reported difference would be over-sensitive to typedef names.

## `sources/libabigail/tests/data/test-diff-dwarf/test20-add-fn-parm-v0.c`
C function baseline. Shared object exports `add(int,int)`. Integration role: parameter-count change reference case.

## `sources/libabigail/tests/data/test-diff-dwarf/test20-add-fn-parm-v1.c`
Variant changes signature to `add(int,int,int)`. Risk: straightforward ABI break with same symbol name, ideal for call-interface diagnostics.

## `sources/libabigail/tests/data/test-diff-dwarf/test21-redundant-fn-v0.cc`
Baseline for redundant function-diff marking. `struct S { int m0; }` is used by both `foo(S*)` and `bar(S&)`. Study note: when `S` changes, reports should avoid noisy duplication across both functions.

## `sources/libabigail/tests/data/test-diff-dwarf/test21-redundant-fn-v1.cc`
Variant adds `char m1` to `S` while function set stays the same. Integration role: one underlying type change fan-outs to multiple function interfaces.

## `sources/libabigail/tests/data/test-diff-dwarf/test22-changed-parm-c-v0.c`
C baseline exporting `foo(int)`. Purpose is single-parameter basic-type comparison. Straightforward shared-library fixture.

## `sources/libabigail/tests/data/test-diff-dwarf/test22-changed-parm-c-v1.c`
Variant changes `foo` parameter from `int` to `char`. Risk: same symbol, narrower argument type; useful for C ABI diagnostics without C++ mangling noise.

## `sources/libabigail/tests/data/test-diff-dwarf/test24-added-fn-parms-v0.c`
Baseline with zero-argument `fun()`. Integration role: compare against illegal/changed same-name signature overloading in C source.

## `sources/libabigail/tests/data/test-diff-dwarf/test24-added-fn-parms-v1.c`
Defines `fun()` and then another `fun(unsigned,char,int)` in C. Study note: source is intentionally provocative because C has no overloading; the fixture likely targets compiler/debug behavior around duplicate names and added parameters rather than portable C semantics.

## `sources/libabigail/tests/data/test-diff-dwarf/test25-removed-fn-parms-v0.c`
Starting point of the previous pattern with only `fun(unsigned,char,int)`. Integration role: compare removal of all parameters.

## `sources/libabigail/tests/data/test-diff-dwarf/test25-removed-fn-parms-v1.c`
Variant reduces `fun` to zero parameters. Risk/study note: same caveat as `test24-*`; it probes ABI tooling around radical signature replacement under one symbol name.

## `sources/libabigail/tests/data/test-diff-dwarf/test26-added-parms-before-variadic-v0.c`
Baseline for variadic signature evolution. It defines `fun1`/`fun2` with `(const char*, ...)` and `fun3`/`fun4` with `(const char*, const int*, ...)`; bodies only touch named parameters to keep them emitted. Integration role: adding fixed parameters before `...`.

## `sources/libabigail/tests/data/test-diff-dwarf/test26-added-parms-before-variadic-v1.c`
Variant inserts an extra named parameter before the ellipsis in each function. Risk: variadic ABI compatibility is subtle, so this isolates fixed-parameter growth ahead of `...`.

## `sources/libabigail/tests/data/test-diff-dwarf/test27-local-base-diff-v0.cc`
Baseline local base-class change fixture. `base` has `m0`, `S : base` adds its own `m0`, and functions expose both `base&` and `S*`. Study note: intended to see how a base-type change propagates to local derived usage.

## `sources/libabigail/tests/data/test-diff-dwarf/test27-local-base-diff-v1.cc`
Variant adds `char m1` to `base` only. Integration role: check that `bar(base&)` and `foo(S*)` reflect base-layout changes with sensible redundancy handling.

## `sources/libabigail/tests/data/test-diff-dwarf/test28-vtable-changes-v0.cc`
Vtable baseline where `S` has one non-virtual `bar()` and virtual `baz()`/`foo()`. Only `S::bar()` is defined; free functions `baz` and `foo` are unrelated. Study note: the absence of definitions for the virtuals keeps focus on vtable shape from declarations.

## `sources/libabigail/tests/data/test-diff-dwarf/test28-vtable-changes-v1.cc`
Variant makes `bar()` virtual and adds virtual destructor `~S()`. Risk: this reorders/extends the vtable and changes object ABI even though method bodies remain trivial.

## `sources/libabigail/tests/data/test-diff-dwarf/test29-vtable-changes-v0.cc`
Baseline class with virtual destructor and one virtual `fn0()`. Integration role: compare appending a new virtual slot.

## `sources/libabigail/tests/data/test-diff-dwarf/test29-vtable-changes-v1.cc`
Variant adds virtual `fn1()`. Study note: simple end-of-vtable growth case.

## `sources/libabigail/tests/data/test-diff-dwarf/test3-v0.cc`
Baseline nested-typedef/member-use fixture. `C0` defines `typedef int Int` and member `m0`; `C1::foo(C0&)` references the type. Integration role: compare added member inside `C0` while preserving typedef spelling.

## `sources/libabigail/tests/data/test-diff-dwarf/test3-v1.cc`
Variant adds `char m1` to `C0` and initializes it. Risk: tests that nested typedef noise does not obscure the actual layout addition.

## `sources/libabigail/tests/data/test-diff-dwarf/test30-vtable-changes-v0.cc`
Baseline with destructor and virtuals `fn0`, `fn1`. Purpose is vtable insertion-position comparison. Study note: same as `test29` but with an existing two-slot body.

## `sources/libabigail/tests/data/test-diff-dwarf/test30-vtable-changes-v1.cc`
Variant inserts `fvtable_breaker()` between `fn0` and `fn1`. Risk: more severe than append-only changes because downstream slot numbers move.

## `sources/libabigail/tests/data/test-diff-dwarf/test31-vtable-changes-v0.cc`
Baseline identical in shape to `test30-v0`: destructor, `fn0`, `fn1`. Integration role: compare removal from middle/end of virtual set.

## `sources/libabigail/tests/data/test-diff-dwarf/test31-vtable-changes-v1.cc`
Variant removes `fn0`, leaving destructor and `fn1`. Study note: classic vtable contraction/slot-shift case.

## `sources/libabigail/tests/data/test-diff-dwarf/test32-fnptr-changes-v0.cc`
Function-pointer type-change fixture. `class S` has three function-pointer members taking/returning `int`; free API includes typedef `callback=int(*)(int)`, `fn0` returning it, `fn1` returning pointer-to-function returning `double`, and `fn2(callback)`. Integration role: compare function-pointer subtype evolution in fields, returns, and params.

## `sources/libabigail/tests/data/test-diff-dwarf/test32-fnptr-changes-v1.cc`
Variant changes `fnptr0` parameter type, replaces `fnptr1`/`fnptr2` with `void*` and `int`, switches `callback` return to `void`, and changes `fn1` return. Risk: exercises distinctions between function pointers and non-function scalars/pointers.

## `sources/libabigail/tests/data/test-diff-dwarf/test33-fnref-changes-v0.cc`
Reference-to-function analogue of the previous test. `class S` stores function references, `callback` is `int(&)(int)`, and helper functions expose those types in return/parameter positions. Study note: verifies that libabigail handles reference-wrapped function types separately from pointers.

## `sources/libabigail/tests/data/test-diff-dwarf/test33-fnref-changes-v1.cc`
Variant changes one function-ref signature and replaces others with references to pointer/scalar types; `callback` now returns `void`, and `fn1` return type changes too. Risk: these are strong ABI changes in low-level type nodes that can be easy to mis-render.

## `sources/libabigail/tests/data/test-diff-dwarf/test35-pr19173-libfoo-long.c`
Bug-regression source compiled four ways via GCC/Clang and with/without `-DLONG`. The only ABI surface is global array `buggy_symbol` sized `5` or `10` under `#ifdef LONG`. Integration role: compare compiler/debug disagreement around array size changes from bug 19173.

## `sources/libabigail/tests/data/test-diff-dwarf/test36-ppc64-aliases-v0.cc`
PPC64-specific baseline. `struct S` has constructors, destructor, and `int m0`; comments require `-O2 -shared` on ppc64, where constructor/destructor aliases are ABI-relevant. Study note: platform specificity matters because PPC64 emits notable function aliases.

## `sources/libabigail/tests/data/test-diff-dwarf/test36-ppc64-aliases-v1.cc`
Variant adds `int m1` and initializes it in `S(int)`. Integration role: check alias-rich PPC64 symbol handling when underlying class layout changes.

## `sources/libabigail/tests/data/test-diff-dwarf/test37-union-v0.cc`
Baseline union ABI fixture. `union some_union_type` has `int m0` and `char m1`; `foo(some_union_type*)` exports usage. Study note: union size/alignment are driven by max member.

## `sources/libabigail/tests/data/test-diff-dwarf/test37-union-v1.cc`
Variant adds nested `struct S` member `m2` to the union. Risk: union grows to accommodate `S`, altering layout while signature stays pointer-based.

## `sources/libabigail/tests/data/test-diff-dwarf/test38-union-v0.cc`
Baseline union with members `int m0`, `char m1`, `S m2`. Purpose is compare member removal without changing the largest member type. Integration role: report semantic change even if size may remain dominated by `S`.

## `sources/libabigail/tests/data/test-diff-dwarf/test38-union-v1.cc`
Variant removes `m0`, leaving `char m1` and `S m2`. Study note: useful for testing union member-set diffs distinct from size diffs.

## `sources/libabigail/tests/data/test-diff-dwarf/test39-union-v0.cc`
Baseline union containing `S` where `S` has two `int` members. Integration role: compare indirect union change via nested struct growth.

## `sources/libabigail/tests/data/test-diff-dwarf/test39-union-v1.cc`
Variant extends nested `S` with `char S_member2`. Risk: union may retain same max alignment class but still changes size/layout through the nested aggregate.

## `sources/libabigail/tests/data/test-diff-dwarf/test4-v0.cc`
Baseline class-by-value fixture. `C0` has private `int m0`; `foo(C0)` takes it by value. Study note: access level is private, so compare against public/typedef-spelled variant.

## `sources/libabigail/tests/data/test-diff-dwarf/test4-v1.cc`
Variant makes `m0` public and introduces typedef `c0_type` used by `foo`. Intended to test that typedef spelling and access changes are represented correctly around a by-value parameter.

## `sources/libabigail/tests/data/test-diff-dwarf/test40-v0.c`
Three-struct baseline for inserted/removed/changed-member classification. `foo`, `bar`, and `baz` read `S1::m0`, `S2::m0`, and `S3::to_change` respectively. Integration role: compare one inserted field, one removed field, and one type change in one fixture set.

## `sources/libabigail/tests/data/test-diff-dwarf/test40-v1.c`
Variant adds leading `inserted_member` to `S1`, removes leading `to_remove` from `S2`, and changes `S3::to_change` from `int` to `unsigned`. Study note: functions still read the same named fields, isolating structural ABI drift from behavioral changes.

## `sources/libabigail/tests/data/test-diff-dwarf/test42-PR21296-clanggcc.cc`
Large reduced testcase for clang/gcc DWARF differences around templates, tuple internals, forwarding, and move semantics. Important symbols are `STR`, the hand-rolled `std` utilities/templates, `tpl`, `my_forward_as_tuple`, hidden `call`, and exported `clang()`. Risk/study note: this is a compiler-debug-format compatibility regression fixture, so the template structure and reference-category machinery are the core signal.

## `sources/libabigail/tests/data/test-diff-dwarf/test43-PR22913-v0.c`
Bug-regression baseline using typedefs to pointers to anonymous structs. `Struct0Ptr` points to one-char struct; `Struct1Ptr` points to two-char struct; `f0`/`f1` read through them. Integration role: ensure changes in anonymous pointee definitions behind typedefs are tracked.

## `sources/libabigail/tests/data/test-diff-dwarf/test43-PR22913-v1.c`
Variant keeps `Struct0Ptr` stable and shrinks the anonymous pointee behind `Struct1Ptr` to one field. Study note: useful for checking identifier stability when the struct itself has no tag name.

## `sources/libabigail/tests/data/test-diff-dwarf/test44-anon-struct-union-v0.cc`
Anonymous-union member-change baseline. `S0::m0` is a named member of anonymous union type `union {int d; char c;}`, and comments say reports must flatten that anonymous representation. Integration role: human-readable diff-path formatting.

## `sources/libabigail/tests/data/test-diff-dwarf/test44-anon-struct-union-v1.cc`
Variant replaces the anonymous-union-typed `m0` with plain `int m0`. Risk/study note: same member name, radically different type node; output naming matters.

## `sources/libabigail/tests/data/test-diff-dwarf/test45-anon-dm-change-v0.cc`
Baseline for anonymous/non-anonymous data-member transitions. `S0` has named members; `S1` has anonymous struct exposing `m0`/`m01` plus named `m1`. Integration role: compare representation changes, not just raw types.

## `sources/libabigail/tests/data/test-diff-dwarf/test45-anon-dm-change-v1.cc`
Variant turns `S0` into an anonymous union carrier and `S1` into fully named fields. Risk: field accessibility paths change even when leaf names look similar.

## `sources/libabigail/tests/data/test-diff-dwarf/test5-v0.cc`
Baseline return-by-value fixture. `class C0` has private `m0`; `foo()` returns `C0`. Integration role: compare public/typedef-spelled equivalent.

## `sources/libabigail/tests/data/test-diff-dwarf/test5-v1.cc`
Variant turns `C0` into a `struct`, adds typedef `c0_type`, and returns that typedef from `foo()`. Study note: intended mostly as a no-op or near-no-op representation test.

## `sources/libabigail/tests/data/test-diff-dwarf/test6-v0.cc`
Baseline rename test. `S0` has `int m1` and `char m2`; `foo(S0&)` anchors layout. Integration role: compare pure member-name change.

## `sources/libabigail/tests/data/test-diff-dwarf/test6-v1.cc`
Variant renames `m2` to `m12` without changing type or order. Study note: should surface as naming-only change, not layout change.

## `sources/libabigail/tests/data/test-diff-dwarf/test7-v0.cc`
Baseline static-data-member fixture. `struct S` only declares static `int m1`, defines it out of class, and exposes `foo(S&)`. Integration role: compare static-member addition independent of object size.

## `sources/libabigail/tests/data/test-diff-dwarf/test7-v1.cc`
Variant adds static `char m0` plus usage in `foo`. Risk: static storage changes ABI symbol set but not instance layout.

## `sources/libabigail/tests/data/test-diff-dwarf/test8-v0.cc`
Single-inheritance baseline. `B0` contains `char m0`; `S : B0` adds `int m0`; constructors are defined out of line. Integration role: compare introduction of multiple inheritance.

## `sources/libabigail/tests/data/test-diff-dwarf/test8-v1.cc`
Variant changes `B0` to class form, adds second base `B1` with `unsigned m0`, and changes `S` to inherit both with `char m0`. Risk: base layout, object size, and potentially vptr/base offsets all change.

## `sources/libabigail/tests/data/test-diff-dwarf/test9-v0.cc`
Thread-local variable baseline. Exports `__thread int global_var0`, `global_var1`, and `foo()`. Integration role: TLS variable type/set comparison.

## `sources/libabigail/tests/data/test-diff-dwarf/test9-v1.cc`
Variant changes `global_var0` to `char`, keeps `global_var1`, and adds `__thread unsigned global_var2`. Study note: TLS symbol and type changes are the point, not function behavior.

## `sources/libabigail/tests/data/test-diff-filter/PR24787-one.c`
Filter-regression baseline. It defines enum `FooFilter` and `do_something(FooFilter)` using `printf`. Integration role: compare enum-typed parameter versus plain integral parameter and ensure filtering logic treats the real type change correctly.

## `sources/libabigail/tests/data/test-diff-filter/PR24787-two.c`
Variant changes `do_something` parameter to `unsigned int` while keeping the same enum definition present. Risk/study note: tests whether unused-but-declared enum types wrongly dominate parameter comparison.

## `sources/libabigail/tests/data/test-diff-filter/test-PR24731-v0.c`
Union-member-order baseline. `union u` members are `int a; char c; short s;`, and `test_func(union u)` only discards the value. Integration role: compare harmless union declaration reordering.

## `sources/libabigail/tests/data/test-diff-filter/test-PR24731-v1.c`
Variant reorders union members to `a, s, c`. Study note: since union layout is order-insensitive, this should usually be filtered or ignored as non-ABI-significant.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-1-v0.c`
Baseline plain struct `S {a,b,c,d}` with `foo(struct S*)`. Integration role: compare transformation into anonymous union/struct overlay that preserves field access.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-1-v1.c`
Variant wraps `a/b/c` inside anonymous union/struct with `tag[3]` overlay and leaves `d` trailing. Risk: representation is richer, but filtering should understand compatibility of anonymous overlays.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-2-v0.c`
Another plain-struct baseline with `a,b,c,d`. Purpose is nested anonymous aggregate filtering. `foo` only anchors the type.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-2-v1.c`
Variant nests `b` and `c` inside anonymous struct/union layers and adds `added_char` over `c`. Study note: probes how deep anonymous wrappers affect redundancy/filter logic.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-3-v0.c`
Baseline `struct S { a,b,c,d; }`. Integration role: compare anonymous-wrapper plus union introduction around the first member.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-3-v1.c`
Variant moves `a` into nested anonymous structs inside a union that also exposes `new_union_member`. Risk: same accessible member may now coexist with new overlapping storage, which filtering must classify carefully.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-4-v0.c`
Zero-length-array baseline. `struct S` starts with `uint64_t marker[0]` then `a,b,c`; `func` writes `a`. Integration role: compare overlaying zero-length array with anonymous union/struct while preserving offsets.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-4-v1.c`
Variant wraps `marker[0]`, `a`, and `b` in an anonymous union/struct pair and leaves `c` outside. Study note: tests filter behavior around GNU zero-length arrays and anonymous overlays.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-5-v0.c`
Plain struct baseline with `a,b,c`. Integration role: compare anonymous union wrapping of each scalar field.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-5-v1.c`
Variant turns `a` and `b` into anonymous unions with alternate `char` aliases `a_1` and `b_1`, nested inside an anonymous struct. Risk: overlapping alternatives should not necessarily be reported as destructive changes to the primary field view.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-6-v0.c`
Minimal baseline `struct S { int a; }`. Purpose is compare adding an anonymous union alternative. `foo` writes `a`.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-6-v1.c`
Variant changes `a` into an anonymous union containing `int a` and `char added`. Study note: field `a` remains accessible at the same place, so this is a filtering edge case.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-7-v0.c`
Baseline `struct S {a,b,c,d}` for two-overlay comparison. Integration role: compare splitting the struct into two anonymous union/struct overlays.

## `sources/libabigail/tests/data/test-diff-filter/test-PR25661-7-v1.c`
Variant overlays `a,b` with `tag1[2]` and `c,d` with `tag2[2]` using two anonymous unions. Risk: tests whether equivalent grouped storage is filtered as compatible.

## `sources/libabigail/tests/data/test-diff-filter/test-PR26309-v0.c`
Typedef baseline. `changed` is `int`, used by `changed_fun(changed)`. Integration role: compare pure typedef underlying-type change.

## `sources/libabigail/tests/data/test-diff-filter/test-PR26309-v1.c`
Variant changes `changed` to `long`. Study note: even though the function spelling is stable, ABI really changes because the typedef resolves differently.

## `sources/libabigail/tests/data/test-diff-filter/test-PR26684.c`
Single-source DWARF4 vs DWARF5 comparison fixture. `struct pea` includes bitfields `a,b,c`, and global `p` ensures emission; comments specify compiling once with `-gdwarf-4` and once with `-gdwarf-5`. Integration role: debug-format-version equivalence, not source evolution.

## `sources/libabigail/tests/data/test-diff-filter/test-PR26739-2-v0.c`
Qualifier-sharing regression baseline. `array_type1` is `const int[5]`, `array_type2` is `volatile array_type1`, and `struct A` uses `volatile array_type1 m`; functions `f0`/`f1`/`f2` exercise each type path. Study note: comments explain the key invariant that cloned qualified nodes must not accidentally mutate shared typedefs.

## `sources/libabigail/tests/data/test-diff-filter/test-PR26739-2-v1.c`
Variant removes `volatile` from `struct A::m` but keeps `array_type2` unchanged. Risk: only `struct A` should differ; if `f2(array_type2)` changes too, type sharing/editing is broken.

## `sources/libabigail/tests/data/test-diff-filter/test-PR26739-v0.c`
Qualifier/typedef baseline. `immutable` is `const int[7]`, `monster` aliases it, and `struct A` embeds `monster q`. Integration role: compare equivalent const-array qualification expressed differently.

## `sources/libabigail/tests/data/test-diff-filter/test-PR26739-v1.c`
Variant spells the same idea as `plain[7]` then `const plain monster`. Study note: this should be ABI-equivalent despite typedef reshuffling.

## `sources/libabigail/tests/data/test-diff-filter/test-PR27331-v0.c`
Bitfield baseline. `struct S` has a one-bit named field `var`; `fun(struct S)` returns it. Integration role: compare unnamed leading bitfield insertion.

## `sources/libabigail/tests/data/test-diff-filter/test-PR27331-v1.c`
Variant adds unnamed `int :1` before `var:1`. Risk/study note: offset changes can matter even though the visible member name is unchanged.

## `sources/libabigail/tests/data/test-diff-filter/test-PR27598-v0.cc`
Union-with-method baseline. `union S` contains method `bar()` and data member `needed`; `fun(S)` calls the method. Integration role: compare removal of the only data member.

## `sources/libabigail/tests/data/test-diff-filter/test-PR27598-v1.cc`
Variant removes `needed`, leaving only the member function. Study note: a union/class with no data payload is an odd ABI corner case.

## `sources/libabigail/tests/data/test-diff-filter/test-PR29387-v0.c`
Typedef baseline for mixed signed-char parameters. `Integer=int`, and `f0`/`f1` combine it with `char` and `unsigned char`. Integration role: compare widening the typedef underlying type.

## `sources/libabigail/tests/data/test-diff-filter/test-PR29387-v1.c`
Variant makes `Integer` a `long int`. Risk: helps ensure filtering does not discard real typedef-underlying-type changes just because the functions are trivial.

## `sources/libabigail/tests/data/test-diff-filter/test-PR29811-0-v0.c`
Unknown-size array declaration baseline. It declares but does not define `unsigned int is_basic_table[];`. Integration role: compare declaration-only vs defined array of inferred size.

## `sources/libabigail/tests/data/test-diff-filter/test-PR29811-0-v1.c`
Variant defines `is_basic_table[] = {0};`. Study note: intended to examine how unknown-size arrays normalize once a size becomes inferable.

## `sources/libabigail/tests/data/test-diff-filter/test-PR29811-unknown-size-array-dwarf-ctf.c`
Cross-debug-format unknown-size-array fixture. It declares `extern unsigned int is_basic_table[];` then defines it with one element, and comments require one DWARF and one CTF build. Integration role: consistency across debug backends for flexible/unknown array representation.

## `sources/libabigail/tests/data/test-diff-filter/test-multi-array1-v0.cc`
Multi-array baseline with global `int tab[4][3] = {};` and `foo()` reading `tab[3][2]`. Purpose is array-shape diffing on globals, not structs. Risk: access expression intentionally becomes out-of-range in the variant.

## `sources/libabigail/tests/data/test-diff-filter/test-multi-array1-v1.cc`
Variant changes global shape to `tab[3][4]` but leaves `foo()` indexing `tab[3][2]`. Study note: source correctness is secondary; ABI interest is the global array type change.

## `sources/libabigail/tests/data/test-diff-filter/test0-v0.cc`
Baseline class-change fixture for filter logic. It defines bases `B0S0`, `B0S1`, derived `S0`, `S1`, and top-level `foo`/`bar`; multiple public interfaces reference the changed classes. Integration role: test redundancy filtering when one class change fans out through several functions.

## `sources/libabigail/tests/data/test-diff-filter/test0-v1.cc`
Variant adds `unsigned m2` to `B0S0`, changes `S0` accessibility/adds `get_member0()`, and makes `S1::member0()` public. Study note: some diffs are user-visible API additions, others are structural noise that filtering should condense.

## `sources/libabigail/tests/data/test-diff-filter/test1-v0.cc`
Baseline comparing struct/class access noise. `C0` is a struct with `m0`, `C1` is a class with private `m1`; `foo(C0&)` and `bar(C1*)` expose both. Integration role: contrast harmless access spelling with real layout change in `C1`.

## `sources/libabigail/tests/data/test-diff-filter/test1-v1.cc`
Variant turns `C0` into class form and adds `char m0` before `int m1` in `C1`. Risk: `C0` may be semantically unchanged while `C1` is not; filtering should separate those.

## `sources/libabigail/tests/data/test-diff-filter/test10-v0.cc`
Baseline with data member `unsigned m` and methods `mem_fn0/1/2`. `foo(S&)` references the type. Integration role: compare large member/function removal while retaining some methods.

## `sources/libabigail/tests/data/test-diff-filter/test10-v1.cc`
Variant strips the data member, constructor, and `mem_fn2`, leaving only `mem_fn0/1`. Study note: intended to test report filtering around removed non-exported/internal members versus exposed type changes.

## `sources/libabigail/tests/data/test-diff-filter/test11-v0.cc`
Baseline where `S0` is consumed only through `S1::member_fn0(S0&)`. Integration role: compare whether leaf-type growth is reported through referencing member functions.

## `sources/libabigail/tests/data/test-diff-filter/test11-v1.cc`
Variant adds `unsigned m2` to `S0` while `S1` and the function signatures stay the same. Risk: filtering may choose to report only the leaf type or both leaf and function.

## `sources/libabigail/tests/data/test-diff-filter/test12-v0.cc`
Baseline static-member-only type. `S` declares static `int m1`; `foo(S&)` anchors the type. Integration role: compare static member addition filtering.

## `sources/libabigail/tests/data/test-diff-filter/test12-v1.cc`
Variant adds static `char m0`. Study note: object instances are unchanged, but symbol set changes.

## `sources/libabigail/tests/data/test-diff-filter/test13-v0.cc`
Single-inheritance baseline, matching the diff-dwarf counterpart. `B0` owns `char m0`, `S : B0` adds `int m0`. Integration role: compare multiple-inheritance introduction under filter rules.

## `sources/libabigail/tests/data/test-diff-filter/test13-v1.cc`
Variant adds base `B1` and changes `S` accordingly. Risk: this is a substantive ABI break; filtering should not over-suppress it.

## `sources/libabigail/tests/data/test-diff-filter/test14-v0.cc`
Baseline leaf type `S {int m0; char m1;}` used by two functions `foo` and `bar`. Integration role: redundancy filtering across multiple consumers.

## `sources/libabigail/tests/data/test-diff-filter/test14-v1.cc`
Variant adds `unsigned m2` to `S`. Study note: only one type change underlies both function diffs.

## `sources/libabigail/tests/data/test-diff-filter/test15-v0.cc`
Baseline variable-only exposure. `struct S` has two members; globals `var1` and `var2` are `S*`. Integration role: compare pointer-target leaf changes via variables.

## `sources/libabigail/tests/data/test-diff-filter/test15-v1.cc`
Variant adds `unsigned m2` to `S`. Risk: since globals are pointers, the report should distinguish pointee change from variable-type spelling sameness.

## `sources/libabigail/tests/data/test-diff-filter/test16-v0.cc`
Self-referential struct baseline. `struct S` contains only `S* m2`; `foo(S&)` uses it. Integration role: compare cyclic type expansion.

## `sources/libabigail/tests/data/test-diff-filter/test16-v1.cc`
Variant inserts `int m0` before `S* m2`. Study note: recursive types can confuse redundancy marking, so this is a focused cyclic-layout test.

## `sources/libabigail/tests/data/test-diff-filter/test17-v0.cc`
Same cyclic baseline as `test16-v0` but with two consuming functions `foo` and `bar`. Integration role: combine cyclic-type and multi-consumer redundancy.

## `sources/libabigail/tests/data/test-diff-filter/test17-v1.cc`
Variant adds `int m0` to recursive `S`. Risk: one recursive leaf change should not explode into noisy duplicate reports.

## `sources/libabigail/tests/data/test-diff-filter/test18-v0.cc`
Baseline scalar-type-change fixture. `struct S` has `int m0; char m1;`, consumed by `foo(S&)`. Integration role: compare signedness/basic-type change on first field.

## `sources/libabigail/tests/data/test-diff-filter/test18-v1.cc`
Variant changes `m0` to `unsigned`. Study note: a leaf basic-type change should be preserved, not hidden as redundant.

## `sources/libabigail/tests/data/test-diff-filter/test19-enum-v0.cc`
Enum baseline identical in spirit to diff-dwarf `test15-v0`. Purpose is how enum-extension is filtered. `foo(E)` anchors the type.

## `sources/libabigail/tests/data/test-diff-filter/test19-enum-v1.cc`
Variant extends enum `E` with `v3`..`v5`. Study note: filtering policy decides whether enumerator growth is considered notable.

## `sources/libabigail/tests/data/test-diff-filter/test2-v0.cc`
Baseline with embedded types `E0`, `E1`, aggregate `C0`, and class `C1`; `foo(C0&)` and `bar(C1&)` expose both. Integration role: compare access-specifier changes and inserted members with nested member types.

## `sources/libabigail/tests/data/test-diff-filter/test2-v1.cc`
Variant turns `E0`, `E1`, and `C0` into classes, adds `char m2` to `C0`, and adds `int m1` to `C1`. Risk: mixed structural and access-only changes give filtering plenty to prune.

## `sources/libabigail/tests/data/test-diff-filter/test20-inline-v0.cc`
Inline-definition baseline. `S::foo()` is defined inside the class and `bar()` calls it. Integration role: compare against out-of-line definition plus body change.

## `sources/libabigail/tests/data/test-diff-filter/test20-inline-v1.cc`
Variant declares `S::foo()` in-class and defines it out-of-line with slightly different body. Study note: representation and semantics both change, but ABI surface may be stable if symbol exposure is equivalent.

## `sources/libabigail/tests/data/test-diff-filter/test21-compatible-vars-v0.cc`
Compatibility baseline for deeply qualified pointer-to-pointer-to-pointer variables. `var0` has type `volatile S const * const * const *` where `S` has `int m0`. Integration role: compare against equivalent typedef spelling.

## `sources/libabigail/tests/data/test-diff-filter/test21-compatible-vars-v1.cc`
Variant introduces `typedef_of_S` and uses it in `var0` with otherwise identical qualifiers. Intended as ABI-equivalent; filtering should suppress typedef-spelling noise.

## `sources/libabigail/tests/data/test-diff-filter/test22-compatible-fns-v0.c`
Function-parameter compatibility baseline mirroring the previous variable case. `func0` takes `volatile struct S const * const * const *`. Integration role: compare typedef-based spelling.

## `sources/libabigail/tests/data/test-diff-filter/test22-compatible-fns-v1.c`
Variant uses typedef `typedef_of_S` in `func0` while keeping effective type the same. Study note: a good no-op compatibility case.

## `sources/libabigail/tests/data/test-diff-filter/test23-redundant-fn-parm-change-v0.c`
Baseline `add(int,int)`. Purpose is compare both parameter types changing together. Integration role: filtering of redundant per-parameter reports.

## `sources/libabigail/tests/data/test-diff-filter/test23-redundant-fn-parm-change-v1.c`
Variant changes both parameters to `float`. Risk: there are two leaf changes but really one function-signature break; report condensation matters.

## `sources/libabigail/tests/data/test-diff-filter/test24-compatible-vars-v0.c`
Array-variable compatibility baseline. `struct S { int m0; }` and global `struct S a[2];`. Integration role: compare typedef-spelled equivalent array variable.

## `sources/libabigail/tests/data/test-diff-filter/test24-compatible-vars-v1.c`
Variant adds `typedef_of_S` and declares `typedef_of_S a[2];`. Intended ABI-equivalent fixture for global arrays.

## `sources/libabigail/tests/data/test-diff-filter/test25-cyclic-type-v0.cc`
Cyclic-type baseline with `struct S { int m0; S* m2; }` and `foo(S&)`. Integration role: compare recursive leaf growth while avoiding infinite diff traversal.

## `sources/libabigail/tests/data/test-diff-filter/test25-cyclic-type-v1.cc`
Variant adds `char m1` to recursive `S`. Study note: another recursion plus redundancy stress case.

## `sources/libabigail/tests/data/test-diff-filter/test26-qualified-redundant-node-v0.cc`
Qualified redundant-node baseline. Nested type `FooStruct::Embedded` is referenced by pointers in `S`, then `typedef S TypedefOfS` and `typedef const TypedefOfS ConstTypedefOfS` feed `foo(ConstTypedefOfS*)`. Integration role: ensure qualified/typedef wrapper nodes don’t cause duplicated reporting.

## `sources/libabigail/tests/data/test-diff-filter/test26-qualified-redundant-node-v1.cc`
Variant adds `char m1` to `FooStruct::Embedded`. Risk: the underlying leaf changes once but is reachable through multiple qualified/typedef layers.

## `sources/libabigail/tests/data/test-diff-filter/test27-redundant-and-filtered-children-nodes-v0.cc`
Baseline with three pointee structs `S0`, `S1`, `S2`, aggregate `S`, and functions `foo(S&)` and `bar(S1*, S2*) -> S0*`. Integration role: differentiate changed child nodes from unchanged/filterable ones.

## `sources/libabigail/tests/data/test-diff-filter/test27-redundant-and-filtered-children-nodes-v1.cc`
Variant changes `S0` by adding `char m1` and adds typedef renames for all three structs, while pointer uses mix original and renamed spellings. Study note: only `S0` structurally changes; the others add naming noise.

## `sources/libabigail/tests/data/test-diff-filter/test28-redundant-and-filtered-children-nodes-v0.cc`
Baseline C++ special-member fixture. Class `s` has `int m0`, public default and copy constructors, and consumers `foo(s&)`, `bar(s*)`. Integration role: compare private copy constructor plus member addition.

## `sources/libabigail/tests/data/test-diff-filter/test28-redundant-and-filtered-children-nodes-v1.cc`
Variant adds `char m1` and makes copy constructor private. Risk: one layout change plus access-change on special member should be summarized cleanly.

## `sources/libabigail/tests/data/test-diff-filter/test29-finer-redundancy-marking-v0.cc`
Baseline base/inherited redundancy test. `base` has `m0`, `inherited : base` adds `m0`, and functions expose `base&`, `base` by value, and `inherited*`. Integration role: finer-grained propagation of a base change.

## `sources/libabigail/tests/data/test-diff-filter/test29-finer-redundancy-marking-v1.cc`
Variant adds `char m1` to `base`. Study note: `bar`, `baz`, and `foo` all depend on the same root change but with different directness.

## `sources/libabigail/tests/data/test-diff-filter/test3-v0.cc`
Baseline where `foo(int,char)` is independent, but `bar(int,S&)` exposes small `struct S { char m1; }`. Integration role: compare added typedef/member noise while retaining some unchanged API.

## `sources/libabigail/tests/data/test-diff-filter/test3-v1.cc`
Variant adds typedef `Char`, member `m0`, typedef `Int`, and uses `Int` in `foo`. Risk: `bar` sees real struct growth; `foo` may be typedef-only equivalent.

## `sources/libabigail/tests/data/test-diff-filter/test32-ppc64le-struct-change-v0.c`
PPC64LE-specific baseline. `struct S { int m0; }` is used by `bar` and `foo`; comments require building on ppc64le. Integration role: platform-specific ABI diff behavior with simple struct change.

## `sources/libabigail/tests/data/test-diff-filter/test32-ppc64le-struct-change-v1.c`
Variant adds `char m1` to `S`. Study note: same simple change as many x86 fixtures, but on ppc64le to catch backend-specific calling/layout behavior.

## `sources/libabigail/tests/data/test-diff-filter/test36-1-v0.c`
First TU in a two-file shared-library baseline. It defines `struct S { int m0; }` and `foo_1(struct S*)`; build comments show it must be linked with `test36-2-v0.c`. Integration role: cross-TU type unification.

## `sources/libabigail/tests/data/test-diff-filter/test36-1-v1.c`
Variant changes `m0` to `unsigned int`, matching the companion TU. Risk: type evolution must be unified consistently across both object files.

## `sources/libabigail/tests/data/test-diff-filter/test36-2-v0.c`
Second TU baseline defines `struct S { int m0; int m1; }` and `foo_2(struct S*)`. Integration role: package-level diff where the same tag `S` has a different definition in another TU.

## `sources/libabigail/tests/data/test-diff-filter/test36-2-v1.c`
Variant changes both members to `unsigned int`. Study note: package diffing must reconcile per-TU type graphs, not assume a single canonical header.

## `sources/libabigail/tests/data/test-diff-filter/test37-v0.cc`
Baseline with three unrelated structs `A`, `B`, `C`, each `int m0`, and functions `f1`, `f2`, `f3`. Integration role: compare simultaneous repeated leaf changes across independent types.

## `sources/libabigail/tests/data/test-diff-filter/test37-v1.cc`
Variant changes each `m0` from `int` to `char`. Risk: report should avoid excessive repetition while still identifying all three impacted interfaces.

## `sources/libabigail/tests/data/test-diff-filter/test38/Makefile`
Build script for executable-order/package filtering test. It compiles `test38-a.c`, `test38-b.c`, `test38-c.c` and links `test38-v0` with object order `a b c` and `test38-v1` with `a c b`; integration role is checking whether object/link order affects discovered ABI when opaque internal helper types differ. Study note: `test38.h` is the only shared public header.

## `sources/libabigail/tests/data/test-diff-filter/test38/test38-a.c`
Main program for the `test38` package fixture. It depends on `test38.h`, creates `container_type`, and calls `bar` and `baz`; its role is just to force both code paths into the final binary.

## `sources/libabigail/tests/data/test-diff-filter/test38/test38-b.c`
One implementation unit in `test38`. It privately defines `struct stub_type { unsigned int m0; char m2; }` and exports `bar(struct container_type*)`; since `stub_type` is not in the public header, it is internal noise. Risk/study note: object ordering may surface or hide this private type.

## `sources/libabigail/tests/data/test-diff-filter/test38/test38-c.c`
Companion implementation unit with a different private `struct stub_type` adding `long m3`, and exported `baz(struct container_type*)`. Integration role: package-level internal-type conflict that should not leak through the public API.

## `sources/libabigail/tests/data/test-diff-filter/test38/test38.h`
Public header for `test38`. It forward-declares `struct opaque_type`, defines `container_type` with `struct stub_type* s`, and declares `bar`/`baz`. Risk: `stub_type` is referenced but not declared here, so the package intentionally relies on private TU-local definitions to test filtering of opaque/internal details.

## `sources/libabigail/tests/data/test-diff-filter/test39/Makefile`
Build script for another package-level opaque-type test. It separately links `test39-v0` from `test39-*-v0.c` and `test39-v1` from the `v1` set plus shared `test39-main.c`; integration role is comparing two packages with same public header shape but differing private struct definitions across TUs.

## `sources/libabigail/tests/data/test-diff-filter/test39/test39-a-v0.c`
Baseline implementation unit exporting `bar` and `baz` against `struct container_type*`. It depends only on `test39.h`; no private type definition appears here. Role: stable public entry points.

## `sources/libabigail/tests/data/test-diff-filter/test39/test39-a-v1.c`
Same as the previous file for v1. Study note: keeping this TU identical isolates private-opaque changes to the other TUs.

## `sources/libabigail/tests/data/test-diff-filter/test39/test39-b-v0.c`
Baseline private opaque definition one. It defines `struct opaque_type { int m0; }` and exports `foo1(struct container_type*)`. Integration role: one contributor to the package-level opaque type.

## `sources/libabigail/tests/data/test-diff-filter/test39/test39-b-v1.c`
Variant extends `opaque_type` with `char m1`. Risk: private opaque growth should not necessarily pollute public API diffs if suppression/filtering is correct.

## `sources/libabigail/tests/data/test-diff-filter/test39/test39-c-v0.c`
Second private opaque definition baseline. It defines `struct opaque_type { unsigned m0; }` and exports `foo2(struct container_type*)`. Integration role: conflicting private definitions across TUs.

## `sources/libabigail/tests/data/test-diff-filter/test39/test39-c-v1.c`
Variant extends this alternate `opaque_type` with `unsigned char m1`. Study note: package diffing must manage multiple incompatible hidden definitions behind one public pointer type.

## `sources/libabigail/tests/data/test-diff-filter/test39/test39-main.c`
Shared main for `test39`. It creates `container_type` and calls `bar` and `baz`, serving only to pull the interface into the executable. No ABI signal beyond dependency on `test39.h`.

## `sources/libabigail/tests/data/test-diff-filter/test39/test39.h`
Public header for `test39`. It forward-declares `opaque_type`, defines `container_type` holding `opaque_type*`, and declares `bar`, `baz`, `foo1`, `foo2`. Integration role: public opaque-pointer surface shielding divergent private definitions.

## `sources/libabigail/tests/data/test-diff-filter/test4-v0.cc`
Baseline access-suppression fixture. `C0` has private constructor helper `foo(const C0&)`, free `foo(const C0&)`, and `C1::bar(C0&)`; integration role is compare accessibility changes on a class whose public exposure is limited through references. Study note: `C0`’s constructor itself is private here.

## `sources/libabigail/tests/data/test-diff-filter/test4-v1.cc`
Variant makes `C0` a `class` with public `foo(const C0&)`; constructor remains not visibly public. Risk: intended to distinguish access-level changes from actual type-layout changes.

## `sources/libabigail/tests/data/test-diff-filter/test40-v0.cc`
Baseline cv-qualification-on-parameter test. `foo(const S, int, const bool)` takes small value type `S { int m; }`, and `bar()` calls it. Integration role: compare removal of top-level `const` on a scalar parameter.

## `sources/libabigail/tests/data/test-diff-filter/test40-v1.cc`
Variant changes third parameter from `const bool` to `bool` only. Study note: top-level cv on by-value params is usually ABI-irrelevant and should be filtered accordingly.

## `sources/libabigail/tests/data/test-diff-filter/test42-leaf-report-v0.cc`
Leaf-report baseline. `struct C` contains `leaf* m0`, and `fn(C&)` uses it. Integration role: compare whether changes in the pointed-to leaf type are surfaced directly.

## `sources/libabigail/tests/data/test-diff-filter/test42-leaf-report-v1.cc`
Variant extends `leaf` with `char m1` while `C` stays a pointer holder. Risk: leaf-only reporting versus repeating the change on `C` is the filtering concern.

## `sources/libabigail/tests/data/test-diff-filter/test43-decl-only-def-change-leaf-report-v0.cc`
Declaration-only baseline. `struct S;` is incomplete, and `foo(S*)` uses only the pointer. Integration role: compare definition appearance for a formerly opaque type.

## `sources/libabigail/tests/data/test-diff-filter/test43-decl-only-def-change-leaf-report-v1.cc`
Variant provides full definition `struct S { int m; }`. Study note: tooling must decide whether moving from opaque to defined pointee is reportable in a pointer-only API.

## `sources/libabigail/tests/data/test-diff-filter/test44-anonymous-data-member-v0.c`
Anonymous-member baseline. `S1` has anonymous union `{ int b; float c; }`; `S2` has anonymous struct `{ int b; float c; }`; `foo`/`bar` access `b`. Integration role: compare adding a member inside anonymous aggregates.

## `sources/libabigail/tests/data/test-diff-filter/test44-anonymous-data-member-v1.c`
Variant adds `char e` to both anonymous aggregates. Risk: field addition occurs inside flattened anonymous-member namespaces, which can complicate diff paths.

## `sources/libabigail/tests/data/test-diff-filter/test45-basic-type-change-v0.cc`
Baseline for non-redundant basic-type changes. `S0`, `S1`, `S2` each hold `int* m0`; functions return `int&`, `int*`, `const int`, and `int`. Integration role: ensure leaf basic-type changes are not incorrectly marked redundant just because multiple user-defined types share them.

## `sources/libabigail/tests/data/test-diff-filter/test45-basic-type-change-v1.cc`
Variant changes all three `m0` members to `char*` and adjusts return types accordingly. Study note: comments explicitly say only user-defined-type repetition should be treated as redundant, not basic type changes.

## `sources/libabigail/tests/data/test-diff-filter/test46-fn-return-qual-change-v0.c`
Baseline function returning `const char*`. Purpose is compare return-type qualifier stripping. Minimal symbol surface: only `foo()`.

## `sources/libabigail/tests/data/test-diff-filter/test46-fn-return-qual-change-v1.c`
Variant returns `char*`. Risk: pointee cv-qualification changes are semantically meaningful even if pointer width is unchanged.

## `sources/libabigail/tests/data/test-diff-filter/test47-filter-void-ptr-change-v0.c`
Baseline void-pointer filter fixture. `S0` has `void* m0`; typedef `POINTER = const void*`; `S1` uses `POINTER`; functions `foo` and `bar` anchor both. Integration role: compare conversion from typeless pointers to typed pointers.

## `sources/libabigail/tests/data/test-diff-filter/test47-filter-void-ptr-change-v1.c`
Variant changes `S0::m0` to `int*` and `POINTER` to `const char*`. Study note: many filters treat `void*` specially, so this checks that real pointee typing changes are still visible.

## `sources/libabigail/tests/data/test-diff-filter/test5-2-v0.cc`
Baseline return-by-value/vtable fixture. `class C0` has private `m0` and virtuals `vfn1()` and `unsigned vfn2(char)`; `foo()` returns `C0`. Integration role: compare both access and virtual return-type change.

## `sources/libabigail/tests/data/test-diff-filter/test5-2-v1.cc`
Variant uses `struct C0`, keeps `m0`, changes `vfn2` return type to `int`, and returns typedef `c0_type`. Risk: vtable slot type changes are ABI-significant, unlike mere typedef spelling.

## `sources/libabigail/tests/data/test-diff-filter/test5-3-v0.cc`
Baseline similar to `test5-2-v0.cc`. Purpose is compare against a version where only typedef spelling changes, not virtual signatures.

## `sources/libabigail/tests/data/test-diff-filter/test5-3-v1.cc`
Variant turns `C0` into `struct` and returns typedef `c0_type`, but keeps virtual signatures the same. Study note: comment typo `.cch` is likely intentional noise; ABI-wise this should be near-equivalent.

## `sources/libabigail/tests/data/test-diff-filter/test5-v0.cc`
Baseline by-value parameter test with `class C0` private `m0` and `foo(C0)`. Integration role: compare against public/typedef version for filtering.

## `sources/libabigail/tests/data/test-diff-filter/test5-v1.cc`
Variant makes `m0` public and uses typedef `c0_type` in `foo`. Intended as mostly representational change.

## `sources/libabigail/tests/data/test-diff-filter/test6-v0.cc`
Baseline typedef return-type fixture. `return_type` is `unsigned char`, and `foo()` returns it. Integration role: compare underlying basic return-type change.

## `sources/libabigail/tests/data/test-diff-filter/test6-v1.cc`
Variant changes `return_type` to `unsigned int`. Risk: same function spelling, different ABI-level scalar return.

## `sources/libabigail/tests/data/test-diff-filter/test7-v0.cc`
Baseline named-struct return-type fixture. `return_type` is a struct with `unsigned char m0`; `foo()` returns it. Integration role: compare renamed-but-structurally-identical return type.

## `sources/libabigail/tests/data/test-diff-filter/test7-v1.cc`
Variant renames the return struct to `other_return_type` without changing layout. Study note: tests name-based versus structural equivalence handling.

## `sources/libabigail/tests/data/test-diff-filter/test8-v0.cc`
Baseline rename-only struct change. `S0` has members `m1` and `m2`; `foo(S0&)` uses it. Integration role: compare member-name change filtering.

## `sources/libabigail/tests/data/test-diff-filter/test8-v1.cc`
Variant renames `m2` to `m12`. Intended as a naming-only diff.

## `sources/libabigail/tests/data/test-diff-filter/test9-v0.cc`
Baseline small class with single member function `mem_fn0()`. `foo(S&)` exposes the type. Integration role: compare added state and methods.

## `sources/libabigail/tests/data/test-diff-filter/test9-v1.cc`
Variant adds data member `m0`, constructor, and `mem_fn1()`. Risk: structural and symbol additions are bundled in one simple fixture.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/dirpkg-0-dir1/obj-v0.c`
CTF package baseline directory 0/1. Shared object defines `struct S { int mem0; }` and `bar(struct S*)`; comment requires `-gctf`. Integration role: directory-package comparison against a sibling package with grown `S`.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/dirpkg-0-dir2/obj-v0.c`
CTF comparison package with `struct S { int mem0; char mem1; }`. Study note: same function surface, different struct layout, under CTF debug info.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/dirpkg-1-dir1/obj-v0.c`
C++-compiled CTF baseline despite `.c` name/comments mentioning `g++`. It defines `struct S { int mem0; }` and `bar(struct S*)`. Integration role mirrors `dirpkg-0` but with C++ front-end.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/dirpkg-1-dir2/obj-v0.c`
C++/CTF comparison package where `S` gains `char mem1`. Risk: ensures CTF package diffing behaves similarly under C++-style compilation.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/dirpkg-2-dir1/obj-v0.c`
CTF package baseline with two exposed types: `S0 { int mem0; }` and empty `S1`, used by `bar` and `foo`. Integration role: multi-type package diff.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/dirpkg-2-dir2/obj-v0.c`
Comparison package where `S0` grows `char mem1` and `S1` gains `int mem2`. Study note: both public types change together.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/dirpkg-3-dir1/obj-v0.c`
Another multi-type CTF baseline identical in source shape to `dirpkg-2-dir1`. Integration role likely pairs with different suppression/reporting expectations at a higher test harness layer.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/dirpkg-3-dir2/obj-v0.c`
Companion package identical in source shape to `dirpkg-2-dir2`. Risk/study note: duplicated source sets often support different command-line modes or suppression scenarios elsewhere.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/symlink-dir-test1/dir1/targets/foo.c`
CTF symlink-target baseline. `struct S { int m0; }` and `f(struct S*)` are built as `libfoo.so`; directory naming suggests the higher-level test traverses symlinked package trees. Integration role: path-resolution plus package diffing.

## `sources/libabigail/tests/data/test-diff-pkg-ctf/symlink-dir-test1/dir2/targets/foo.c`
Comparison symlink-target with `S` extended by `char m1`. Study note: intended to verify symlink traversal does not change ABI comparison results.

## `sources/libabigail/tests/data/test-diff-pkg/dirpkg-0-dir1/obj-v0.cc`
Non-CTF package baseline. `struct S { int mem0; }` has a default constructor and `bar(S&)`; built as shared object with DWARF. Integration role mirrors the CTF package tests for regular debug info.

## `sources/libabigail/tests/data/test-diff-pkg/dirpkg-0-dir2/obj-v0.cc`
Comparison package where `S` gains `char mem1`. Purpose is the same as its CTF counterpart but under DWARF.

## `sources/libabigail/tests/data/test-diff-pkg/dirpkg-1-dir1/obj-v0.cc`
Another package baseline identical to `dirpkg-0-dir1`. Study note: repeated directory sets likely back different `abidiff --d1/--d2` package traversal modes.

## `sources/libabigail/tests/data/test-diff-pkg/dirpkg-1-dir2/obj-v0.cc`
Comparison package identical to `dirpkg-0-dir2`. Integration role same as above.

## `sources/libabigail/tests/data/test-diff-pkg/dirpkg-2-dir1/obj-v0.cc`
Multi-type package baseline with `S0 { int mem0; }`, empty `S1`, and functions `bar(S0&)`, `foo(S1&)`. Integration role: package diff across multiple exported types.

## `sources/libabigail/tests/data/test-diff-pkg/dirpkg-2-dir2/obj-v0.cc`
Comparison package where `S0` gains `char mem1` and `S1` gains `int mem2`. Risk: multiple independent type changes within one package diff.

## `sources/libabigail/tests/data/test-diff-pkg/dirpkg-3-dir1/obj-v0.cc`
Duplicate-source baseline of the previous multi-type package. Study note: likely supports alternate package-comparison settings outside this prompt.

## `sources/libabigail/tests/data/test-diff-pkg/dirpkg-3-dir2/obj-v0.cc`
Duplicate-source comparison package of the previous variant. Same ABI signal: `S0` and `S1` both change.

## `sources/libabigail/tests/data/test-diff-pkg/symlink-dir-test1/dir1/targets/foo.c`
DWARF symlink-target baseline. `struct S { int m0; }` and `f(struct S*)` are the public surface. Integration role: package diff through symlinked directories.

## `sources/libabigail/tests/data/test-diff-pkg/symlink-dir-test1/dir2/targets/foo.c`
Comparison symlink-target with `char m1` added to `S`. Risk: path indirection should not affect the reported struct change.

## `sources/libabigail/tests/data/test-diff-suppr/PR27267/include-dir-v0/include.h`
Public header for suppression regression PR27267. It forward-declares `opaque_enum` and `opaque_struct`, typedefs them, and declares `fn(opaque_struct*, opaque_enum*)`. Integration role: keep public API opaque so internal definition changes can be selectively suppressed.

## `sources/libabigail/tests/data/test-diff-suppr/PR27267/include-dir-v1/include.h`
Identical public header for the v1 side. Study note: unchanged headers isolate the diff to internal enum/struct definitions in the source file.

## `sources/libabigail/tests/data/test-diff-suppr/PR27267/v0.c`
Baseline implementation defines `opaque_enum { e0,e1 }`, `opaque_struct { opaque_enum m0; }`, and `fn`. Purpose is suppression testing where public headers expose only opaque declarations. Risk: internal changes should be suppressible if policy targets them.

## `sources/libabigail/tests/data/test-diff-suppr/PR27267/v1.c`
Variant extends `opaque_enum` with `e2`, grows `opaque_struct` with `m1`, and updates `fn`. Integration role: verify suppression can hide internal opaque-type growth behind stable public declarations.

## `sources/libabigail/tests/data/test-diff-suppr/PR28073/PR28073-bitfield-removed.c`
Reference file for bitfield-removal suppression tests. `struct bigstruct` has no bitfields, just `name[128]` and `other`; `access_bigstruct` anchors it. Integration role: compare against the conditional-bitfield fixture.

## `sources/libabigail/tests/data/test-diff-suppr/PR28073/PR28073.c`
Conditional before/after bitfield fixture. `struct bigstruct` includes `bitfield0:1` and optionally `bitfield1:1` unless `BEFORE` is defined; compile comments specify two outputs. Study note: isolates added/removed bitfield handling, including source positions inside packed storage.

## `sources/libabigail/tests/data/test-diff-suppr/PR31646/test-PR31646-v0.cc`
Baseline opaque-pointer suppression test. `opaque` has two ints, `type` holds `opaque*`, and `fun(type&)` returns `opaque*`. Integration role: compare opaque pointee growth plus function return-type change.

## `sources/libabigail/tests/data/test-diff-suppr/PR31646/test-PR31646-v1.cc`
Variant adds `char m_inserted` to `opaque` and changes `fun(type&)` to return `void`. Risk: combines suppressible pointee change with non-suppressible function-signature change.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-at-1-v0.c`
Baseline simple struct `foo { char p[8]; }` plus trivial `main`. Integration role: compare insertion of a leading member.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-at-1-v1.c`
Variant changes layout to `{ int x; char p[4]; }`. Study note: same total nominal bytes but very different structure, useful for suppression predicates keyed on inserted members.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-at-2-v0.c`
Baseline `struct foo { long x; long y; }` with trivial `foo()` function. Integration role: compare type change on existing member rather than insertion.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-at-2-v1.c`
Variant changes `y` to `unsigned long`. Study note: despite filename, this case is really about member-type mutation.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-at-3-v0.c`
Baseline `struct foo { long x; char y; }`. Integration role: compare appending a trailing member.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-at-3-v1.c`
Variant appends `char z`. Risk: exact insertion position is after all previous user fields, so suppression rules about “inserted at end” can be exercised.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-between-1-v0.c`
Baseline struct with explicit “padding-like” members `__special_padding_space1..3` after `member0`/`member1`. Integration role: compare inserting a real data member into an intended spare region.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-between-1-v1.c`
Variant replaces `__special_padding_space1` with `correctly_inserted_data_member`. Study note: designed for suppression heuristics that treat additions into designated padding slots specially.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-between-1-v2.c`
Variant inserts `data_member_incorrectly_inserted` before `member1`. Risk: should fail any “padding-only insertion” suppression rule.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-between-1-v3.c`
Variant appends `data_member_incorrectly_inserted` after all padding markers. Study note: also not a padding-space substitution case.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-inserted-between-1-v4.c`
Variant inserts `data_member_incorrectly_inserted` between `member1` and the designated padding fields. Integration role: check positional suppression logic.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-v0.cc`
Baseline with `S0` and `S1`; `foo(S0&)` and `bar(S1*)` expose both. Integration role: compare one suppressible added member versus one unsuppressed added member.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-data-member-v1.cc`
Variant adds `suppressed_added_member` to `S0` and `non_suppressed_added_member` to `S1`. Study note: suppression configuration outside this prompt is expected to discriminate between the two types.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-strict-flexible-array-data-member-conversion-v0.c`
Baseline for strict flexible-array conversion. `struct foo` ends with `int flex[1];` and global `S` forces emission. Integration role: compare one-element trailing array to true flexible array.

## `sources/libabigail/tests/data/test-diff-suppr/test-has-strict-flexible-array-data-member-conversion-v1.c`
Variant changes trailing member to `int flex[];`. Risk/study note: many ABIs treat these as compatible under specific policies, so suppression is central.

## `sources/libabigail/tests/data/test-diff-suppr/test0-type-suppr-v0.cc`
Baseline PIMPL-style suppression test. `MyType` contains forward-declared nested `Private* priv`, and `Private` is defined with `int m0`; `foo(MyType*)` is public. Integration role: suppress changes to nested private implementation type.

## `sources/libabigail/tests/data/test-diff-suppr/test0-type-suppr-v1.cc`
Variant adds `char m1` to `MyType::Private`. Study note: public surface is stable except for the private pointee definition.

## `sources/libabigail/tests/data/test-diff-suppr/test1-typedef-suppr-v0.c`
Baseline typedef-targeted suppression test. Header exposes `a_type` via typedef and `b_type` by tag only; source defines both with `int m_int` and exports `foo(a_type*)`, `bar(struct b_type*)`. Integration role: selective suppression by typedef name versus raw struct name.

## `sources/libabigail/tests/data/test-diff-suppr/test1-typedef-suppr-v1.c`
Variant adds leading `char m_char` to both `a_type` and `b_type` definitions and updates functions accordingly. Risk: suppression rules should be able to target one exposure form and not the other.

## `sources/libabigail/tests/data/test-diff-suppr/test1-typedef-suppr.h`
Public header for the previous pair. It forward-declares `a_type` and typedefs it, forward-declares `b_type` without typedef alias, and declares `foo`/`bar`. Integration role: creates two distinct naming paths for otherwise similar opaque structs.

## `sources/libabigail/tests/data/test-diff-suppr/test10-changed-parm-c-v0.c`
Baseline shared-library C function `foo(int,int)`. Integration role: compare signature/return-type change under suppression rules.

## `sources/libabigail/tests/data/test-diff-suppr/test10-changed-parm-c-v1.c`
Variant changes `foo` to return `float` and take `(float,float)`. Study note: big scalar ABI change likely should remain visible unless explicitly suppressed.

## `sources/libabigail/tests/data/test-diff-suppr/test11-add-data-member-v0.cc`
Baseline `struct S { char m0; }` with `foo(S*)`. Integration role: compare significant tail growth from tiny struct.

## `sources/libabigail/tests/data/test-diff-suppr/test11-add-data-member-v1.cc`
Variant grows `S` to `char m0; char m1; int m2;`. Risk: good target for “added data member” suppression patterns.

## `sources/libabigail/tests/data/test-diff-suppr/test12-add-data-member-v0.cc`
Baseline `struct S { char m0; int m1; }`. Purpose is compare inserted members around existing aligned field. `foo(S*)` anchors the type.

## `sources/libabigail/tests/data/test-diff-suppr/test12-add-data-member-v1.cc`
Variant inserts `char m_inserted1` before `m1` and appends `char m_inserted2`. Study note: mixed middle and end insertions let suppression rules test positional sensitivity.

## `sources/libabigail/tests/data/test-diff-suppr/test13-suppr-through-pointer-v0.cc`
Baseline type `S { int m0; }` used by `bar(S*)`, `foo(S)`, and `fu(S**)`. Integration role: suppression propagation through direct value, pointer, and pointer-to-pointer use sites.

## `sources/libabigail/tests/data/test-diff-suppr/test13-suppr-through-pointer-v1.cc`
Variant adds `char m1` to `S`. Risk: suppression might hide pointer-mediated impacts but not value-passed ones, depending on policy.

## `sources/libabigail/tests/data/test-diff-suppr/test14-suppr-non-redundant-v0.cc`
Baseline `struct S { int m0; }` with consumers `bar(S&)` and `baz(S*)`. Integration role: compare a single type change while checking that non-redundant public uses are not all suppressed away.

## `sources/libabigail/tests/data/test-diff-suppr/test14-suppr-non-redundant-v1.cc`
Variant adds `char m1` to `S`. Study note: filename suggests the test ensures suppression does not incorrectly mark all consequences redundant.

## `sources/libabigail/tests/data/test-diff-suppr/test15-suppr-added-fn-v0.cc`
Baseline with `struct S { int m0; }` and only `bar(S&)`. Integration role: compare added overload/function plus type growth.

## `sources/libabigail/tests/data/test-diff-suppr/test15-suppr-added-fn-v1.cc`
Variant adds `char m1` to `S` and adds zero-arg `bar()`. Risk: suppression may target added function while leaving struct change.

## `sources/libabigail/tests/data/test-diff-suppr/test16-suppr-removed-fn-v0.cc`
Baseline has `struct S { int m0; }`, `bar(S*)`, and zero-arg `bar()`. Integration role: compare removed overload alongside type growth.

## `sources/libabigail/tests/data/test-diff-suppr/test16-suppr-removed-fn-v1.cc`
Variant changes `S` to include `unsigned bar;` and removes the zero-arg function. Study note: name collision between member `bar` and removed function helps exercise symbol/type filtering independence.

## `sources/libabigail/tests/data/test-diff-suppr/test17-suppr-added-var-v0.cc`
Baseline with `struct S { int m0; }` and global `S* var0`. Integration role: compare added variable plus struct growth.

## `sources/libabigail/tests/data/test-diff-suppr/test17-suppr-added-var-v1.cc`
Variant adds `char m1` to `S` and new global `int var1`. Risk: suppression may target the added variable but not the changed pointee type.

## `sources/libabigail/tests/data/test-diff-suppr/test18-suppr-removed-var-v0.cc`
Baseline with `S* var0` and extra `int var1`. Integration role: compare removed variable plus struct growth.

## `sources/libabigail/tests/data/test-diff-suppr/test18-suppr-removed-var-v1.cc`
Variant adds `char m1` to `S` and removes `var1`. Study note: pairs with the previous file for variable-removal suppression.

## `sources/libabigail/tests/data/test-diff-suppr/test19-suppr-added-fn-sym-v0.cc`
Symbol-only suppression baseline without debug info. Only `foo()` exists. Integration role: compare added function symbol when type info is absent.

## `sources/libabigail/tests/data/test-diff-suppr/test19-suppr-added-fn-sym-v1.cc`
Variant adds `bar()`. Study note: suppression must work on raw symbol names.

## `sources/libabigail/tests/data/test-diff-suppr/test2-struct-suppr-v0.cc`
Baseline with public `struct S` and `class C`, each holding one `int`. `foo(S&)` and `bar(C&)` expose both. Integration role: compare symmetric added members under type-name-based suppression.

## `sources/libabigail/tests/data/test-diff-suppr/test2-struct-suppr-v1.cc`
Variant adds `char inserted_char_member` to both `S` and `C`. Risk: suppression may intentionally cover one or both categories.

## `sources/libabigail/tests/data/test-diff-suppr/test20-suppr-removed-fn-sym-v0.cc`
Symbol-only baseline with `bar()` and `foo()`. Integration role: compare removal of one symbol and addition of others under suppression.

## `sources/libabigail/tests/data/test-diff-suppr/test20-suppr-removed-fn-sym-v1.cc`
Variant keeps `bar()` but replaces `foo()` with `baz()` and `foobar()`. Study note: raw symbol diff only, no debug data.

## `sources/libabigail/tests/data/test-diff-suppr/test21-suppr-added-var-sym-v0.cc`
Symbol-only variable baseline with `int global_var0`. Integration role: compare added global symbols without debug info.

## `sources/libabigail/tests/data/test-diff-suppr/test21-suppr-added-var-sym-v1.cc`
Variant adds `char global_var1` and `unsigned global_var2`. Risk: suppression by variable symbol name should be testable here.

## `sources/libabigail/tests/data/test-diff-suppr/test22-suppr-removed-var-sym-v0.cc`
Symbol-only variable baseline with three globals `global_var0`, `global_var1`, `global_var2`. Integration role: compare removals plus replacement.

## `sources/libabigail/tests/data/test-diff-suppr/test22-suppr-removed-var-sym-v1.cc`
Variant leaves `global_var0` and introduces `double global_var3`, removing the other two. Study note: pure symbol-table variable churn.

## `sources/libabigail/tests/data/test-diff-suppr/test23-alias-filter-v0.c`
Baseline alias/versioned-symbol suppression test. `struct S { int m0; }`, implementation `__private_function(S*)`, two public aliases `function1`/`function2`, and `.symver` mappings create versioned alias symbols. Integration role: ensure changes behind aliased/private implementations can be filtered appropriately.

## `sources/libabigail/tests/data/test-diff-suppr/test23-alias-filter-v1.c`
Variant adds `char inserted_member` to `S` while keeping the alias/version structure identical. Risk: one internal type change reaches three symbol names through aliasing.

## `sources/libabigail/tests/data/test-diff-suppr/test24-soname-v0.cc`
SONAME-stable suppression baseline. `struct S { int m0; }` with getter/setter and `foo(S&)`; comments set `-soname=libtest24-soname`. Integration role: compare struct growth while SONAME remains constant.

## `sources/libabigail/tests/data/test-diff-suppr/test24-soname-v1.cc`
Variant adds `char m1` to `S` but keeps the same SONAME. Study note: useful when suppression should ignore specific type changes without masking metadata stability.

## `sources/libabigail/tests/data/test-diff-suppr/test25-typedef-v0.c`
Baseline typedef-based private type suppression. `Type` aliases `PrivateType0`, `TypePtr` is pointer to `PrivateType1`; `bar(Type*)` and `baz(TypePtr)` expose both. Integration role: suppress by typedef target names.

## `sources/libabigail/tests/data/test-diff-suppr/test25-typedef-v1.c`
Variant adds `char m1` to both private structs. Risk: public API names remain typedef-driven, but underlying definitions change.

## `sources/libabigail/tests/data/test-diff-suppr/test26-loc-suppr-v0.cc`
Baseline local-header suppression test. Header forward-declares `S` and `func0(S*)`; source defines `S { int m0; }`. Integration role: suppression based on declaration location/header.

## `sources/libabigail/tests/data/test-diff-suppr/test26-loc-suppr-v1.cc`
Variant adds `char added_member` to `S`. Study note: public header still exposes only an opaque pointer.

## `sources/libabigail/tests/data/test-diff-suppr/test26-loc-suppr.h`
Public header for the previous pair. It forward-declares `struct S` and `void func0(S*)`. Role: lets suppression target the opaque public declaration site rather than the private definition site.

## `sources/libabigail/tests/data/test-diff-suppr/test27-add-aliased-function-v0.cc`
Baseline C++ object with only `foo()`. Integration role: compare added aliased function symbol in object-file context.

## `sources/libabigail/tests/data/test-diff-suppr/test27-add-aliased-function-v1.cc`
Variant adds `bar()` and alias `baz` to mangled `_Z3barv`. Study note: suppression may need to treat alias introduction differently from real implementation addition.

## `sources/libabigail/tests/data/test-diff-suppr/test28-add-aliased-function-v0.c`
C analogue baseline with only `foo()`. Purpose matches the previous C++ case without mangling complications.

## `sources/libabigail/tests/data/test-diff-suppr/test28-add-aliased-function-v1.c`
Variant adds `bar()` and alias `baz` to `bar`. Risk: C alias names are simpler, isolating suppression behavior from mangled target names.

## `sources/libabigail/tests/data/test-diff-suppr/test29-soname-v0.cc`
SONAME-stable baseline with `struct S { int m0; static S* sm0; }`. Integration role: compare instance-layout change while static member and SONAME remain.

## `sources/libabigail/tests/data/test-diff-suppr/test29-soname-v1.cc`
Variant adds `char m1` to `S`, keeps `sm0` and SONAME identical. Study note: static member should not distract from object-layout change.

## `sources/libabigail/tests/data/test-diff-suppr/test3-struct-suppr-v0.cc`
Baseline with both `S` and `C` passed together to `foo(S&, C&)`. Integration role: simultaneous suppressible changes across multiple parameter types in one function.

## `sources/libabigail/tests/data/test-diff-suppr/test3-struct-suppr-v1.cc`
Variant adds leading `char inserted_char_member` to both `S` and `C`. Risk: one function carries two changed user types.

## `sources/libabigail/tests/data/test-diff-suppr/test30-include-dir-v0/test30-pub-lib-v0.h`
Public header for the test30 public/private split. `class S` hides nested `priv_type* priv`, and friend/public `public_function(S*)` is the only exported operation. Integration role: keep private implementation behind a stable public header.

## `sources/libabigail/tests/data/test-diff-suppr/test30-include-dir-v1/test30-pub-lib-v1.h`
Unchanged public header for v1. Study note: identical public interface isolates diffs to private headers/implementations.

## `sources/libabigail/tests/data/test-diff-suppr/test30-priv-lib-v0.cc`
Minimal TU including only `test30-priv-lib-v0.h`. Purpose is forcing DWARF/vtable emission for `non_defined_class` in a private library context. Integration role: split private/public libraries with shared internal class.

## `sources/libabigail/tests/data/test-diff-suppr/test30-priv-lib-v0.h`
Private header baseline defining `non_defined_class` with inline virtuals and one undefined virtual `virtual_func1()`, plus `virtual_func_to_be_removed()`. Comments explain it yields a declaration-only-like DWARF shape in some TUs. Risk: vtable and class completeness across libraries are the main study points.

## `sources/libabigail/tests/data/test-diff-suppr/test30-priv-lib-v1.cc`
Private-library implementation variant. It defines an unrelated `opaque_class` plus `private_function(opaque_class*)`; despite including `test30-priv-lib-v1.h`, the exported private function uses a different local class. Study note: this intentionally complicates private/public suppression by mixing similarly named but distinct internal class roles.

## `sources/libabigail/tests/data/test-diff-suppr/test30-priv-lib-v1.h`
Private header variant for `non_defined_class`. It removes `virtual_func_to_be_removed()`, inserts `virtual_func_inserted()`, and reorders declarations. Integration role: vtable change in a private class that the public library also consumes.

## `sources/libabigail/tests/data/test-diff-suppr/test30-pub-lib-v0.cc`
Public library baseline. It includes public/private headers, defines `private_function(non_defined_class*)`, defines `S::priv_type` holding `non_defined_class*`, and exposes `public_function(S*)`. Integration role: public API depends on private class only through nested private storage.

## `sources/libabigail/tests/data/test-diff-suppr/test30-pub-lib-v1.cc`
Variant updates `private_function` to use `virtual_func_inserted()`, grows `S::priv_type` with `int member1`, and changes `public_function` accordingly. Risk: combines private vtable change with growth of a nested private implementation type.

## `sources/libabigail/tests/data/test-diff-suppr/test31-v0.cc`
Namespace-based suppression baseline. Hidden namespace type `hidden::S0` has `int m0`; public namespace only exposes `visible::bar(int)` which internally constructs and passes `S0`. Integration role: suppress internal namespace-only type changes.

## `sources/libabigail/tests/data/test-diff-suppr/test31-v1.cc`
Variant adds `char m1` to `hidden::S0` and updates internal logic, while `visible::bar(int)` signature stays fixed. Study note: ideal for namespace-targeted suppression.

## `sources/libabigail/tests/data/test-diff-suppr/test32-v0.c`
Namespace-return-type suppression baseline despite `.c` extension using C++ namespaces. `priv::foo()` and `pub::bar()` both return `void`. Integration role: compare changes in hidden and public namespaces separately.

## `sources/libabigail/tests/data/test-diff-suppr/test32-v1.c`
Variant changes `priv::foo()` to return `int` and `pub::bar()` to return `char`. Risk: public namespace change should remain visible even if private namespace changes are suppressed.

## `sources/libabigail/tests/data/test-diff-suppr/test33-v0.cc`
Baseline for class-targeted suppression. It includes `test33-v0.h`, defines internal `to_suppress` with methods returning `int`/`char`, and public `to_keep` methods from the header; `foo(to_suppress&)` and `bar(to_keep&)` expose both. Integration role: suppress one class while retaining diffs on another.

## `sources/libabigail/tests/data/test-diff-suppr/test33-v0.h`
Public header baseline for `to_keep`. It declares two methods and `bar(to_keep&)`. Role: separate the visible class from suppressed internal class.

## `sources/libabigail/tests/data/test-diff-suppr/test33-v1.cc`
Variant adds `int member1` to `to_suppress`, changes `method1` return type to `void`, and adds `int member1` to `to_keep` via the header. Study note: both classes change, but expected suppression likely targets only `to_suppress`.

## `sources/libabigail/tests/data/test-diff-suppr/test33-v1.h`
Header variant where `to_keep` gains `int member1`. Integration role: ensures the unsuppressed public class definitely changes.

## `sources/libabigail/tests/data/test-diff-suppr/test34-priv-include-dir-v0/test34-priv-include-v0.h`
Private header baseline with `struct priv { int m0; }` and inline helpers `init1`/`init2`. Integration role: private implementation details included into the build but absent from public API.

## `sources/libabigail/tests/data/test-diff-suppr/test34-priv-include-dir-v1/test34-priv-include-v1.h`
Private header variant grows `priv` to `unsigned m0; char m1;` and updates inline helpers. Risk: private inline code and private struct both change.

## `sources/libabigail/tests/data/test-diff-suppr/test34-pub-include-dir-v0/test34-pub-include-v0.h`
Public header baseline. It forward-declares `priv`, defines `struct S { priv_ptr p; }`, aliases `s_ptr`, and declares `foo`, `bar`, `baz`. Integration role: public API sees only an opaque private pointer.

## `sources/libabigail/tests/data/test-diff-suppr/test34-pub-include-dir-v1/test34-pub-include-v1.h`
Unchanged public header for v1. Study note: useful to isolate private-header-only changes.

## `sources/libabigail/tests/data/test-diff-suppr/test34-v0.c`
Implementation baseline including the v0 public/private headers. Functions `foo`, `bar`, `baz` only manipulate `ptr->p = NULL` and increment locals. Integration role: stable public behavior over a private implementation type.

## `sources/libabigail/tests/data/test-diff-suppr/test34-v1.c`
Variant includes v1 headers; bodies differ only trivially in increment spelling. Risk/study note: public header is unchanged, so meaningful differences come solely from private include content.

## `sources/libabigail/tests/data/test-diff-suppr/test35-leaf-v0.cc`
Baseline leaf suppression test. `C` points to `leaf` and `leaf_to_filter`; `fn(C&)` uses `C`. Integration role: distinguish unsuppressed leaf changes from explicitly filtered leaf-type changes.

## `sources/libabigail/tests/data/test-diff-suppr/test35-leaf-v1.cc`
Variant adds `char m1` to `leaf` and `int added` to `leaf_to_filter`. Study note: expected suppression likely hides `leaf_to_filter` changes but reports `leaf`.

## `sources/libabigail/tests/data/test-diff-suppr/test36-leaf-v0.cc`
Baseline chained-leaf suppression test. `struct_type` points to `leaf2`, which embeds `leaf1`; three interfaces take pointer, reference, and pointer-to-pointer. Integration role: report deep leaf changes through multiple indirections.

## `sources/libabigail/tests/data/test-diff-suppr/test36-leaf-v1.cc`
Variant adds `char m1` to `leaf1`, indirectly altering `leaf2`. Risk: suppression/reporting must decide whether to surface the deepest leaf only or each interface consequence.

## `sources/libabigail/tests/data/test-diff-suppr/test37-opaque-type-header-dir/test37-opaque-type-header-v0.h`
Public header baseline for opaque-type suppression with function pointers. It typedefs opaque/public pointer types, two callback typedefs, public struct `public_struct_type2`, public struct `public_struct_type`, and `bar0(public_struct_pointer_type*)`. Integration role: complex public graph that still hides `opaque_struct` definition.

## `sources/libabigail/tests/data/test-diff-suppr/test37-opaque-type-header-dir/test37-opaque-type-header-v1.h`
Identical public header for v1. Study note: unchanged surface isolates the change to hidden `opaque_struct`.

## `sources/libabigail/tests/data/test-diff-suppr/test37-opaque-type-v0.c`
Baseline opaque-definition source. `opaque_struct` has `m0`, `m1`, and backpointer `m2` to `public_struct_type`; `bar0` ignores its parameter. Integration role: hidden type change propagating through typedefs and function-pointer-bearing public types.

## `sources/libabigail/tests/data/test-diff-suppr/test37-opaque-type-v1.c`
Variant adds `char m3` to `opaque_struct`. Risk: comments note “weird” redundancy paths through typedefs and function types, so suppression graph handling is central.

## `sources/libabigail/tests/data/test-diff-suppr/test38-char-class-in-ini-v0.c`
Baseline tiny fixture for suppression config parsing using POSIX character classes in INI regexes. `struct S { int m0; }` and `foo(struct S*)` provide a minimal diffable unit. Integration role: the interesting part is configuration matching, not code.

## `sources/libabigail/tests/data/test-diff-suppr/test38-char-class-in-ini-v1.c`
Variant keeps `S`/`foo` identical and adds `bar()`. Study note: used to verify symbol-name suppression rules with character-class regex syntax.

## `sources/libabigail/tests/data/test-diff-suppr/test39-opaque-type-v0.c`
Baseline public-header opaque-type test. It includes v0 header, defines `_StructType { int m0; }`, and exports `foo(StructType*)` and `bar(StructType*)`. Integration role: compare changed private definition plus changed public alias target in v1.

## `sources/libabigail/tests/data/test-diff-suppr/test39-opaque-type-v1.c`
Variant grows `_StructType` with `char m1`, adds `_AnotherStructType`, keeps `foo(StructType*)`, and changes `bar` to take `AnotherStructType*`. Risk: mixes suppressible opaque-struct growth with explicit public signature change.

## `sources/libabigail/tests/data/test-diff-suppr/test39-public-headers-dir/test39-header-v0.h`
Public header baseline declaring `StructType` and functions `foo(StructType*)`, `bar(StructType*)`. Integration role: stable public names for opaque-type suppression tests.

## `sources/libabigail/tests/data/test-diff-suppr/test39-public-headers-dir/test39-header-v1.h`
Variant adds typedef `AnotherStructType` and changes `bar` declaration to take it. Study note: unlike many opaque tests, the public header itself changes here.

## `sources/libabigail/tests/data/test-diff-suppr/test4-local-suppr-v0.c`
Baseline local-suppression source. It includes public header, privately defines `struct private_data { int private_data0; }`, and exports `foo(public_type*, a_not_private_type*)`. Integration role: suppression should ignore private-data changes but not public header changes.

## `sources/libabigail/tests/data/test-diff-suppr/test4-local-suppr-v0.h`
Public header baseline. `public_type` contains `struct private_data* priv_`; `a_not_private_type` has `int i`; `foo` is declared. Role: distinguish opaque private member from public by-value structure.

## `sources/libabigail/tests/data/test-diff-suppr/test4-local-suppr-v1.c`
Variant privately adds `char private_data1` to `private_data` and keeps `foo` the same. Study note: comments explicitly say this new private member should be suppressible.

## `sources/libabigail/tests/data/test-diff-suppr/test4-local-suppr-v1.h`
Header variant adds public `unsigned oops` to `public_type` and `char j` to `a_not_private_type`. Risk: comments explicitly mark these as real ABI breaks that should not be suppressed.

## `sources/libabigail/tests/data/test-diff-suppr/test40-enumerator-changes-v0.cc`
Enum suppression baseline. `EnumType` has `e0,e1,e2,enum_count`; `foo(EnumType)` consumes it. Integration role: compare enumerator insertion before a sentinel-like final member.

## `sources/libabigail/tests/data/test-diff-suppr/test40-enumerator-changes-v1.cc`
Variant inserts `e3,e4` before `enum_count`. Study note: suppression may target added enumerators matching sentinel patterns.

## `sources/libabigail/tests/data/test-diff-suppr/test40.1-enumerator-changes-enumerator-changes-v0.c`
Baseline with three enums whose terminal enumerators have names like `ENOM0_LAST`, `ENUM1_MAX`, `LAST_ENUM1_ENUMERATOR`. Functions `fun0/1/2` take each enum. Integration role: suppression matching by enumerator naming conventions.

## `sources/libabigail/tests/data/test-diff-suppr/test40.1-enumerator-changes-enumerator-changes-v1.c`
Variant inserts an extra enumerator before each terminal/sentinel enumerator. Risk: tooling should be able to suppress additions before sentinel-like terminators depending on config.

## `sources/libabigail/tests/data/test-diff-suppr/test41-enumerator-changes-v0.cc`
Baseline with two enums `EnumType0` and `EnumType1`, each ending in a count sentinel, and functions `foo`/`bar`. Integration role: compare simultaneous enum expansion under suppression rules.

## `sources/libabigail/tests/data/test-diff-suppr/test41-enumerator-changes-v1.cc`
Variant inserts one enumerator before each sentinel. Study note: multi-enum version of the previous sentinel pattern.

## `sources/libabigail/tests/data/test-diff-suppr/test42-negative-suppr-type-v0.cc`
Baseline negative-suppression fixture. `type_to_keep` and `type_to_suppress` both have `int m0`, and `func0`/`func1` take them by value. Integration role: verify negative suppression clauses can spare one type while suppressing another.

## `sources/libabigail/tests/data/test-diff-suppr/test42-negative-suppr-type-v1.cc`
Variant adds `char m1` to both types. Risk: only `type_to_keep` should likely remain reportable.

## `sources/libabigail/tests/data/test-diff-suppr/test43-suppr-direct-fn-subtype-v0.cc`
Baseline direct-function-subtype suppression test. `struct type { int m0; }` is passed by value to `func0`. Integration role: suppression on a function’s direct subtype rather than the function symbol itself.

## `sources/libabigail/tests/data/test-diff-suppr/test43-suppr-direct-fn-subtype-v1.cc`
Variant adds `char m1` to `type`. Study note: single-function, single-subtype case keeps suppression matching simple.

## `sources/libabigail/tests/data/test-diff-suppr/test44-suppr-sym-name-not-regexp-v0.c`
Baseline for suppression rules treating symbol names literally, not as regex. It defines variables `test1_variable`, `test2_variable` and functions `test1`, `test2`. Integration role: compare removal/addition with potentially regex-looking names.

## `sources/libabigail/tests/data/test-diff-suppr/test44-suppr-sym-name-not-regexp-v1.c`
Variant leaves only `test1_variable` and `test1`. Risk/study note: suppression configured for exact symbol names must not overmatch the `test*` family.
