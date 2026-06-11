## `sources/libabigail/tests/data/test-diff-suppr/test47-non-reachable-types-v0.c`
Purpose: baseline for suppression of ABI diffs on non-reachable types. Exported surface is only `foo(struct reachable_struct1*)`; `unreachable_struct1`/`unreachable_struct2` are used only inside `static` `private_func`, so study note is that their layout should be debug-info-visible but not part of the public reachable ABI.

## `sources/libabigail/tests/data/test-diff-suppr/test47-non-reachable-types-v1.c`
Purpose: variant of the previous file where only unreachable private-only types change. `reachable_struct1` and exported `foo` stay stable, while `unreachable_struct2` gains `char m2` and `unreachable_struct3` replaces `unreachable_struct1`; risk under test is false-positive ABI reporting for types not reachable from exported symbols.

## `sources/libabigail/tests/data/test-diff-suppr/test48-soname-abixml-v0.c`
Purpose: small C ABI baseline with one exported function. Visible ABI is `struct S { int m0; }` plus `foo(struct S*)`; useful for testing soname/abixml handling with minimal noise.

## `sources/libabigail/tests/data/test-diff-suppr/test48-soname-abixml-v1.c`
Purpose: changed-layout counterpart to `v0`. `struct S` adds `char m1` while `foo(struct S*)` remains the same symbol, so the file isolates a pure type-layout ABI change behind a stable function signature.

## `sources/libabigail/tests/data/test-diff-suppr/test5-fn-suppr-v0.cc`
Purpose: C++ shared-library baseline for function-diff suppression. Important symbols are `S`, `bar(S*)`, and `bar(int, S)`; because one overload passes `S` by value, layout changes in `S` directly affect ABI and suppression matching.

## `sources/libabigail/tests/data/test-diff-suppr/test5-fn-suppr-v1.cc`
Purpose: changed-layout version of the prior C++ overload test. `S` gets a leading `char m0`, changing size/alignment/padding while leaving both `bar` overload names stable; study note is that pointer and by-value uses exercise different ABI sensitivity.

## `sources/libabigail/tests/data/test-diff-suppr/test6-fn-suppr-v0.cc`
Purpose: baseline for function suppression with versioned symbols. Visible items are `bar(S&)` versioned via `asm(".symver ...@VERSION_1.0")`, plus `bar(S1*)` and `bar(int, S2**)`; config note is the required linker version script in the compile comment.

## `sources/libabigail/tests/data/test-diff-suppr/test6-fn-suppr-v1.cc`
Purpose: evolved version of the symbol-versioned function test. `S`, `S1`, and `S2` now inherit from `base` with differing access, so the same exported `bar` overload set exercises suppression against layout/inheritance changes and symbol-version preservation.

## `sources/libabigail/tests/data/test-diff-suppr/test7-var-suppr-v0.cc`
Purpose: baseline for variable-diff suppression with versioned globals. Exported ABI is `var0` and `var1`, both version-tagged with `.symver`, and their pointee types `S0`/`S1` are simple single-int structs.

## `sources/libabigail/tests/data/test-diff-suppr/test7-var-suppr-v1.cc`
Purpose: changed-layout counterpart for versioned variables. `S0` and `S1` both gain a leading `char inserted_member` while exported globals `var0`/`var1` keep the same names and symbol versions; this isolates pointee-type ABI change on variables.

## `sources/libabigail/tests/data/test-diff-suppr/test8-redundant-fn-v0.cc`
Purpose: baseline for redundant function reporting/suppression. Both `foo(S*)` and `bar(S&)` reference the same `struct S`, so one type change may generate repeated diagnostics unless deduplicated.

## `sources/libabigail/tests/data/test-diff-suppr/test8-redundant-fn-v1.cc`
Purpose: changed-layout side of the redundant-function test. `S` adds `char m1` while both functions stay stable, so the test surface is one type change reachable through two exported functions.

## `sources/libabigail/tests/data/test-diff-suppr/test9-changed-parm-c-v0.c`
Purpose: minimal C function-signature baseline. Exported `foo(int)` is the entire ABI, making it suitable for suppression tests on primitive parameter changes.

## `sources/libabigail/tests/data/test-diff-suppr/test9-changed-parm-c-v1.c`
Purpose: changed-signature variant. `foo` now takes `char` instead of `int`; this is a direct parameter-type ABI delta with no struct/debug-info complications.

## `sources/libabigail/tests/data/test-lookup-syms/test0.cc`
Purpose: symbol-lookup fixture mixing C and C++ naming. `foo` is inside `extern "C"` and thus unmangled, `bar(char)` is mangled, and `main` is present; study note is that the file tests lookup across linkage styles.

## `sources/libabigail/tests/data/test-lookup-syms/test1.c`
Purpose: ELF symbol-version lookup fixture. Internal functions `_foo1` and `_foo2` are mapped to public `foo@VERSION_1.0` and default `foo@@VERSION_2.0`; risk under test is distinguishing versioned aliases from implementation names.

## `sources/libabigail/tests/data/test-read-btf/test0.c`
Purpose: BTF reader coverage for enums, union members, qualifiers, arrays, and globals. Key types are `ENUM_TYPE`, `ANOTHER_ENUM_TYPE`, `u_type`, and `foo_type`; `fn0(const foo_type*)` and global `foos[2]` make those types reachable through BTF-emitted debug info.

## `sources/libabigail/tests/data/test-read-btf/test1.c`
Purpose: BTF fixture for forward declarations and opaque pointer use. `struct S`/`union U` are forward-declared then typedef’d, and `fn0(S*, U*)` uses them without definitions; study note is that the reader must preserve incomplete types cleanly.

## `sources/libabigail/tests/data/test-read-common/PR26261/Makefile`
Purpose: build recipe for the PR26261 multi-TU canonicalization fixture. Important config is `CFLAGS=-Wall -g -gctf`, object list expansion, and separate `cleanobjs`/`cleanexe`; integration role is producing one executable from three C translation units with CTF enabled.

## `sources/libabigail/tests/data/test-read-common/PR26261/PR26261-main.c`
Purpose is stated in the comment: ensure multiple function-pointer DIEs canonicalize to the same function type in emitted abixml. Visible dependencies are `PR26261-obja.h` and `PR26261-objb.h`; `wrapped_call(void (*)(int,int), int, int)` is the focal symbol, and the call through `sa.m2` links header-declared function-pointer members into one reachable scenario.

## `sources/libabigail/tests/data/test-read-common/PR26261/PR26261-obja.c`
Purpose: trivial TU defining `fun_obja(struct SA*)`. It depends on `PR26261-obja.h` and mainly serves to make `SA` and its function-pointer members part of a linked multi-file test artifact.

## `sources/libabigail/tests/data/test-read-common/PR26261/PR26261-obja.h`
Purpose: declares the “matching” function-pointer types used in the canonicalization test. Important symbols are `fn_ptr_type_a_t`, `fn_ptr_type_a2_t`, `struct SA` with members `m2`/`m3`, and `fun_obja`; study note is that both typedefs share the same `(int,int)->void` signature.

## `sources/libabigail/tests/data/test-read-common/PR26261/PR26261-objb.c`
Purpose: companion TU defining `fun_objb(struct SB*)`. It depends only on `PR26261-objb.h` and exists to contribute a second independently declared function-pointer shape to the linked test.

## `sources/libabigail/tests/data/test-read-common/PR26261/PR26261-objb.h`
Purpose: declares the intentionally different function-pointer type on the `SB` side. `fn_ptr_type_b_t` has signature `(int,int,char)->void`, `struct SB` stores it in `m2`, and `fun_objb` exposes the type into the test corpus; study note is the visible mismatch with `SA`’s two-parameter typedefs.

## `sources/libabigail/tests/data/test-read-common/PR27700/include-dir/priv.h`
Purpose: private header contributing an `enum foo` definition. Integration role is simple include-path coverage; the enum is used by `test-PR27700.c`, so this file checks whether included private headers are represented correctly.

## `sources/libabigail/tests/data/test-read-common/PR27700/include-dir/pub.h`
Purpose: empty public-header placeholder. Its main value is path/include-dir coverage rather than symbols; risk is around tooling handling empty headers without spurious artifacts.

## `sources/libabigail/tests/data/test-read-common/PR27700/pub-incdir/inc.h`
Purpose: another empty include-path placeholder. Like `pub.h`, it exists to exercise include-directory handling rather than define ABI entities.

## `sources/libabigail/tests/data/test-read-common/PR27700/test-PR27700.c`
Purpose: object-file fixture compiled with both CTF and DWARF, per the comment. Exported `foo(enum foo*)` makes the `enum foo` from `include-dir/priv.h` reachable; study note is that header-origin attribution matters here more than behavior.

## `sources/libabigail/tests/data/test-read-common/crti.c`
Purpose: dummy CRT object exposing `_init` and `_fini` with default visibility. Integration role is explicitly documented: link tests against this object to avoid false positives when system `crti.o` symbol exposure differs across toolchains.

## `sources/libabigail/tests/data/test-read-common/test-PR26568-1.c`
Purpose: debug-info fixture for anonymous struct/union members nested inside `struct A`. `fun(struct A*)` writes through both anonymous paths (`x` and `y`), so reader logic must model overlapping anonymous members correctly.

## `sources/libabigail/tests/data/test-read-common/test-PR26568-2.c`
Purpose: sibling fixture where the outer type itself is `union A` instead of `struct A` containing a union. It exercises the same anonymous-member access pattern but with different top-level type semantics.

## `sources/libabigail/tests/data/test-read-common/test3.c`
Purpose: alias-heavy shared-object fixture. `foo`, `foo__`, and `__foo__` are aliases of `__foo`; integration role is testing multiple alias records while avoiding `_init`/`_fini` noise via the documented `crti.o` linkage.

## `sources/libabigail/tests/data/test-read-common/test4.c`
Purpose: restrict-qualified function-signature fixture. `cpy(char * restrict, const char * restrict, unsigned int)` is the only symbol and is useful for checking qualifier preservation in debug/ABI IR.

## `sources/libabigail/tests/data/test-read-ctf/test-alias.c`
Purpose: CTF reader fixture for function and variable aliases. `alias_func` weak-aliases `main_func`, and `alias_var` weak-aliases `main_var`; study note is that both code and data alias forms appear in one tiny file.

## `sources/libabigail/tests/data/test-read-ctf/test-ambiguous-struct-A.c`
Purpose: CTF fixture for recursive/forward-declared type resolution. `struct A` is forward-declared, referenced from `struct B`, then defined with two embedded `struct B` members; the extra typedef `a_array[50]` and used globals force the reader to materialize the type in multiple contexts.

## `sources/libabigail/tests/data/test-read-ctf/test-ambiguous-struct-B.c`
Purpose: smaller companion to the ambiguous-struct test. It reuses the `A`/`B` recursion pattern with a different final `struct A` layout, helping isolate type-resolution behavior without the array typedef from the previous file.

## `sources/libabigail/tests/data/test-read-ctf/test-anonymous-fields.c`
Purpose: anonymous struct/union field fixture. `struct uprobe_task` exposes `vaddr` and `dup_xol_work` through unnamed subobjects, and global `t` makes the type reachable; risk under test is flattening anonymous fields correctly.

## `sources/libabigail/tests/data/test-read-ctf/test-array-mdimension.c`
Purpose: multidimensional array fixture. The single global `char a[2][3][4][5]` is enough to test array rank, element type, and subrange reconstruction.

## `sources/libabigail/tests/data/test-read-ctf/test-array-of-pointers.c`
Purpose: nested pointer/array/member-type fixture. `css_set` and `cgroup` each contain arrays of `struct state*`, while `task` and `state` reference other forward-declared structs; study note is that this stresses recursive graph construction around arrays of pointers.

## `sources/libabigail/tests/data/test-read-ctf/test-array-size.c`
Purpose: fixed-size and zero-length array fixture. Globals `foo[2]`, `bar[1]`, and `baz[0]` let the reader distinguish normal bounds from GNU zero-length trailing-array style.

## `sources/libabigail/tests/data/test-read-ctf/test-bitfield-enum.c`
Purpose: enum-backed bitfield coverage. `struct input { enum event_kind kind : 16; }` with global `e` checks that the reader preserves both enum type and bit-width.

## `sources/libabigail/tests/data/test-read-ctf/test-bitfield.c`
Purpose: plain integral bitfield coverage with different base types. `struct foo` uses `unsigned`, `struct foobar` uses `unsigned char`, and globals `f`/`fb` keep both representations reachable.

## `sources/libabigail/tests/data/test-read-ctf/test-callback.c`
Purpose: callback-member fixture. `struct test` contains `void (*fn1)(int,long)`, function `f2` matches it, and `assign` stores the pointer; risk is preserving member function-pointer types even though `tt` is uninitialized and runtime behavior is irrelevant.

## `sources/libabigail/tests/data/test-read-ctf/test-callback2.c`
Purpose: self-referential callback type fixture. `struct s0` contains `int (*mem_fun)(struct s0 *)`, and global `s0` makes the type visible; study note is that the parameter references the enclosing incomplete type.

## `sources/libabigail/tests/data/test-read-ctf/test-conflicting-type-syms-a.c`
Purpose: symbol/type-name conflict fixture. Typedefs `a_t` and `b_t` are both `long`, while variable `a` and variable `ignore2` create name/symbol patterns that can collide across TUs.

## `sources/libabigail/tests/data/test-read-ctf/test-conflicting-type-syms-b.c`
Purpose: counterpart to the previous conflict test. It reuses typedef names but exports variable `b` and `ignore1`, helping multi-object readers distinguish symbols from reused typedef identities.

## `sources/libabigail/tests/data/test-read-ctf/test-const-array.c`
Purpose: qualifier-on-array-element fixture. The only entity is `const char a[32]`, so the reader must preserve constness on array element type, not just array shape.

## `sources/libabigail/tests/data/test-read-ctf/test-dynamic-array.c`
Purpose: flexible/zero-length array coverage. `struct S` mixes pointer `a`, zero-length array `b[0]`, and flexible array `c[]`; `use_struct_s` exposes the type without needing any data instances.

## `sources/libabigail/tests/data/test-read-ctf/test-enum-many.c`
Purpose: enumeration stress test with many enumerators and negative starting values. Globals `foo` and `bar` make both `enum e` and large `enum ie` reachable; study note is iterator/lookup coverage, as the comment says.

## `sources/libabigail/tests/data/test-read-ctf/test-enum-symbol.c`
Purpose: unnamed enum plus variable declaration fixture. `primary1` has an anonymous enum type, so the reader must emit an unnamed enum tied to a variable symbol.

## `sources/libabigail/tests/data/test-read-ctf/test-enum.c`
Purpose: smaller enum fixture than `test-enum-many.c`. It covers one simple enum and one enum with implicit successive negative/positive values, both instantiated as globals.

## `sources/libabigail/tests/data/test-read-ctf/test-fallback.c`
Purpose: fallback-path smoke test for CTF frontend selection. The file exports only `int a`; the comment explains that tools run without explicit `--ctf` should still choose the CTF frontend.

## `sources/libabigail/tests/data/test-read-ctf/test-forward-type-decl.c`
Purpose: forward-declaration and circular-reference fixture. `page_t`, `struct rb_node`, `struct page`, and `struct address_space` reference one another through pointers; global `addr` keeps the graph reachable.

## `sources/libabigail/tests/data/test-read-ctf/test-forward-undefine-type-decl.c`
Purpose: undefined forward-declaration fixture. `struct key_type` and `union key_utype` are never defined, but are referenced in callback typedef `key_restrict_link_func_t` and `struct key_restriction`; the reader must preserve incomplete types without inventing bodies.

## `sources/libabigail/tests/data/test-read-ctf/test-functions-declaration.c`
Purpose: function-pointer parameter declaration fixture. `attribute_container_add_device` and `attribute_container_device_trigger` each take a same-shaped callback parameter with different local names, which is useful for canonicalizing repeated function-type declarations.

## `sources/libabigail/tests/data/test-read-ctf/test-linux-module.c`
Purpose: Linux kernel module ABI fixture. Dependencies are `<linux/kernel.h>` and `<linux/module.h>`; important symbols are `global_sym`, `testexport`, `testexport2`, `hello_init`, `hello_exit`, and `EXPORT_SYMBOL`/`module_init`/`module_exit` macros, so the reader must cope with kernel-export conventions and `spinlock_t`.

## `sources/libabigail/tests/data/test-read-ctf/test-list-struct.c`
Purpose: self-referential struct fixture. `struct rb_node_b` has a pointer to itself plus an `int`, and globals `n1`/`n2` make the ADT shape visible.

## `sources/libabigail/tests/data/test-read-ctf/test-struct-iteration.c`
Purpose: rich struct-iteration fixture with named/unnamed subobjects. `struct foo_t` combines scalar fields, self-pointer, named union `named`, nested anonymous struct/union, empty struct/union declarations, and trailing field `after_the_end`; risk is iteration order and omission of intentionally empty members.

## `sources/libabigail/tests/data/test-read-ctf/test0.c`
Purpose: broad CTF executable fixture with globals and qualifiers. It covers exported variables of pointer, array, volatile, float, bitfield-containing anonymous struct `status`, `const struct S`, `restrict` pointer `test_restrict`, and function `foo_1(struct S*)`; compile comment notes the linker flags required to keep CTF variable info in an executable.

## `sources/libabigail/tests/data/test-read-ctf/test1.c`
Purpose: opaque-type then completed-definition fixture. `opaque_enum` and `opaque_struct` are forward-declared, used in `fn`, then defined later; study note is that the reader must merge the incomplete and complete views.

## `sources/libabigail/tests/data/test-read-ctf/test2.c`
Purpose: typedef-vs-spelled-type equivalence fixture. `struct S0` uses `void*`, `struct S1` uses `typedef const void* POINTER`, and functions `foo`/`bar` expose both forms for comparison.

## `sources/libabigail/tests/data/test-read-ctf/test5.c`
Purpose: mixed function-signature coverage. It exercises `const volatile` scalar parameters in `foo`, variadics in `bar`, enum parameters in `bar2`, typedef returns in `baz2`, and a private static function that should not appear in public ABI extraction.

## `sources/libabigail/tests/data/test-read-ctf/test6.c`
Purpose: composite-struct fixture with typedefs and callback member. `struct s0` contains embedded structs `b0`/`b1`, typedef-backed fields `integer`/`byte`, and member `mem_fun f`; `fun` stores itself into `f`, so the file ties together self-referential function pointers and nested record layout.

## `sources/libabigail/tests/data/test-read-ctf/test7.c`
Purpose: implementation TU for the paired header test. `first_type_constructor` initializes members of `struct first_type` and stores its own function pointer into `ctor`, making the callback typedef in the header concretely used.

## `sources/libabigail/tests/data/test-read-ctf/test7.h`
Purpose: shared type/header fixture. It defines typedefs `integer`, `character`, callback typedef `constructor`, forward-declares `struct first_type`, declares `first_type_constructor`, and defines two similarly shaped structs; study note is that `constructor` is untyped `void (*)()` rather than a typed constructor signature.

## `sources/libabigail/tests/data/test-read-ctf/test8.c`
Purpose: generic-void-pointer argument fixture. The only public symbol is `bar(void*)`, useful for verifying that unqualified generic pointers are preserved without accidental typedef decoration.

## `sources/libabigail/tests/data/test-read-ctf/test9.c`
Purpose: array-rich struct fixture. `struct S` contains fixed arrays, pointer arrays, multidimensional arrays, an array of pointers-to-arrays via `d`, and a single-char array `e`; `foo(struct S*)` exists purely to expose that layout.

## `sources/libabigail/tests/data/test-read-dwarf/PR28584/PR28584-smv.cc`
Purpose: static member variable DWARF fixture. `N::S` declares static `int D`, and `int S::D = 17;` provides the out-of-class definition; study note is that only the static data member matters here.

## `sources/libabigail/tests/data/test-read-dwarf/PR29443-missing-xx.cc`
Purpose: anonymous-member name collision fixture. `struct A` contains an anonymous struct with field `xx`, and there is also a global `int xx`; the reader must distinguish injected anonymous-member names from unrelated globals.

## `sources/libabigail/tests/data/test-read-dwarf/PR33090/bug1.c`
Purpose: shared-library fixture with public and private-looking functions. It depends on `interface.h`, defines public `public_func1`/`public_func2`, and extra `_private_func1`; risk under test is likely symbol selection based on naming/export behavior rather than headers alone.

## `sources/libabigail/tests/data/test-read-dwarf/PR33090/bug2.c`
Purpose: companion library to `bug1.c`. It keeps the same public functions from `interface.h` but swaps in `_private_func2`, allowing comparisons where the nominal public ABI stays fixed while internal extra symbols differ.

## `sources/libabigail/tests/data/test-read-dwarf/PR33090/interface.h`
Purpose: minimal public API header for the PR33090 fixtures. Only `public_func1` and `public_func2` are declared, which makes the `_private_*` functions in the C files visibly outside the header-declared surface.

## `sources/libabigail/tests/data/test-read-dwarf/test-fallback.c`
Purpose: DWARF-side fallback smoke test identical in content to the CTF one. It exports only `int a`, and the comment says tools without explicit `--ctf` should fall back to the CTF frontend.

## `sources/libabigail/tests/data/test-read-dwarf/test-pointer-to-member-1.cc`
Purpose: DWARF fixture for C++ pointer-to-member encodings. Important symbols are `pmi`, `pmf`, `pmd`, `pmc`, deduced `pmy`, `pmz`, `pmu`, and `pmcu`, covering data members, member functions, incomplete target class `Y`, anonymous-namespace type `Z`, union members, and cv-qualified member pointers.

## `sources/libabigail/tests/data/test-read-dwarf/test-suppressed-alias.c`
Purpose: alias fixture analogous to the CTF version. `alias_func` weak-aliases `main_func`, and `alias_var` weak-aliases `main_var`; integration role is checking alias suppression/representation in DWARF-based reading.

## `sources/libabigail/tests/data/test-read-dwarf/test0.cc`
Purpose: broad C++ DWARF fixture with namespaces, varargs, references, enums, typedefs, and private static function filtering. `ns0::foo`, `bar`, `baz`, `bar2`, `baz2`, `global`, and `main` are the visible surface; `this_should_not_be_seen_by_bidw` is explicitly a negative-control symbol.

## `sources/libabigail/tests/data/test-read-dwarf/test1.cc`
Purpose: virtual-inheritance class-layout fixture. `struct s0 : virtual b0, virtual b1` defines nested typedefs, ctor/dtor, member function `mem_fun`, and external `foo(s0&)`; risk under test is correct DWARF modeling of virtual bases and member-function types.

## `sources/libabigail/tests/data/test-read-dwarf/test2-0.cc`
Purpose: first TU of a two-file DWZ fixture. It depends on `test2.h`, defines `first_type`’s constructor and `a::build_first_type()`, and the compile comment shows the intended post-link DWZ deduplication step.

## `sources/libabigail/tests/data/test-read-dwarf/test2-1.cc`
Purpose: second TU of the DWZ fixture. It mirrors the first TU for `second_type` and `a::build_second_type()`, contributing duplicate-ish debug type material across translation units.

## `sources/libabigail/tests/data/test-read-dwarf/test2.h`
Purpose: shared header for the DWZ fixture. It defines typedefs `integer`/`character` and two similarly shaped classes `first_type` and `second_type`, each with a declared constructor; study note is that header duplication is intentional to exercise type deduplication.

## `sources/libabigail/tests/data/test-read-dwarf/test23-first-tu.cc`
Purpose: first translation unit in a multi-TU C++ standard-library debug-types-section fixture. It uses `std::string` and `std::cout` in `emit(string&)`, so the linked library carries repeated std type info across TUs.

## `sources/libabigail/tests/data/test-read-dwarf/test23-second-tu.cc`
Purpose: second translation unit for the same debug-types-section scenario. It defines overload `emit(string&, string&)`; study note is that only the overload set differs, while standard-library type usage stays shared.

## `sources/libabigail/tests/data/test-read-dwarf/test24-drop-fns.cc`
Purpose: fixture for dropping or filtering standard-library functions from ABI views. User-defined symbols are `foo(const string&)` and `bar(const string&)`; dependencies are `<iostream>`, `<sstream>`, and `<string>`, and these headers intentionally pull in a large transitive std ABI surface.

## `sources/libabigail/tests/data/test-read-dwarf/test5.cc`
Purpose: minimal DWARF function fixture. The entire surface is `bar(void*)`, useful as a low-noise baseline for generic pointer parameter handling.

## `sources/libabigail/tests/data/test-read-dwarf/test6.cc`
Purpose: fixture for `STB_GNU_UNIQUE`-related symbols. `B::foo()` uses a function-local static `A a`, template `C<T>` has static member `bar`, and exported functions `bar()` and `bleh()` force both patterns into emitted symbols/debug info.

## `sources/libabigail/tests/data/test-read-dwarf/test7.cc`
Purpose: DWARF analogue of the array-rich struct fixture. `S` contains many array forms including flexible-array-style `f[]`, and `foo(S&)` exposes the type; risk is reconstructing trailing unsized arrays in C++ debug info.

## `sources/libabigail/tests/data/test-read-dwarf/test8-qualified-this-pointer.cc`
Purpose: const-qualified `this` pointer fixture. `S::foo() const` is the focal symbol, and the test is about preserving cv-qualification on member-function `this`, not runtime behavior.

## `sources/libabigail/tests/data/test-read-write/test-crc.xml`
Purpose: serialized ABI corpus sample focused on ELF symbol CRCs. It contains only function and variable symbol tables with `crc=` attributes, so study notes should center on modversion-style metadata rather than type graphs.

## `sources/libabigail/tests/data/test-read-write/test0.xml`
Purpose: smallest possible ABI instruction sample. It contains just one `type-decl` for `int`, making it a parser/round-trip smoke test.

## `sources/libabigail/tests/data/test-read-write/test1.xml`
Purpose: namespace nesting smoke test. The only content is `namespace-decl name='foo'` containing `int`, so it checks basic scoped type serialization.

## `sources/libabigail/tests/data/test-read-write/test10.xml`
Purpose: medium-complexity class/inheritance XML fixture. It models primitive types, a pointer type, namespace `ns0::base0` with typedef and static/data members, and `ns1::C` deriving from `base0` with a member function; integration role is validating class/base/member-function serialization.

## `sources/libabigail/tests/data/test-read-write/test11.xml`
Purpose: function-template XML fixture. It defines `ns0::func<T,U>(T,U)->int` via `function-template-decl` and two template type parameters, covering template parameter representation in the read/write layer.

## `sources/libabigail/tests/data/test-read-write/test12.xml`
Purpose: nested-namespace function-template fixture. It contains `ns0::ns1::foo<T,U>` and `ns2::ns3::ns4::bar<T>`, so it exercises deeper namespace stacking plus multiple independent template declarations.

## `sources/libabigail/tests/data/test-read-write/test13.xml`
Purpose: function-template fixture with non-type template parameters and type-composition nodes. `foo` uses template type `T`, a pointer composition `T*`, and non-type template parameter `U`; this file specifically covers composed parameter types inside template parameter lists.

## `sources/libabigail/tests/data/test-read-write/test14.xml`
Purpose: member function-template XML fixture inside a class. `class S` owns a `member-template` containing `foo<T,U>`, so the parser/writer must handle templates nested under class members rather than namespaces.

## `sources/libabigail/tests/data/test-read-write/test15.xml`
Purpose: class-template XML fixture. `class-template-decl` parameterizes class `C<T>` with member typedef `TINT` and two data members, one of template type and one of typedef-resolved `int`; this checks template class body serialization.

## `sources/libabigail/tests/data/test-read-write/test16.xml`
Purpose: member class-template fixture. `class S` contains a `member-template` for nested class template `C<T>` with one templated data member, covering nested-class-template placement in XML.

## `sources/libabigail/tests/data/test-read-write/test17.xml`
Purpose: detailed ABI XML sample for a class `S` with enum member and synthesized constructors. Important details are explicit source locations, `enum E`, member `m2` of enum type, pointer/reference helper types, and multiple ctor encodings (`S`, `__base_ctor`, `__comp_ctor`); study note is constructor representation and source-location persistence.

## `sources/libabigail/tests/data/test-read-write/test18.xml`
Purpose: XML fixture for conversion operators, typedefs, and references. `class S` defines member `a`, conversion operator `operator 1` returning `char`, method `set`, typedef `stype`, and free `foo(stype&)`; risk is correct handling of conversion-operator names and typedef-based references.

## `sources/libabigail/tests/data/test-read-write/test19.xml`
Purpose: multiple-inheritance ABI XML fixture. `S` inherits publicly from `B0` and `B1`, has a private data member, and is passed as `const S&` to `foo`; this tests base-class serialization and qualified reference types.

## `sources/libabigail/tests/data/test-read-write/test2.xml`
Purpose: namespace/type-declaration hierarchy sample. It contains `bar::int32`, `baz::barbaz::int64`, and `foo::int`, useful for verifying multiple top-level namespaces and nested namespace scopes.

## `sources/libabigail/tests/data/test-read-write/test20.xml`
Purpose: richer inheritance/RTTI XML corpus. It models pseudo RTTI classes, classes `B0/B1/B2/S` with public/private and virtual bases, constructor functions, exported `foo`, and RTTI vars like `_ZTI1S`; study note is that this fixture stresses both class-layout and ABI-variable representation.

## `sources/libabigail/tests/data/test-read-write/test21.xml`
Purpose: constructor-heavy simple-class XML sample. `S` contains a self-typedef, data member `m`, copy/default ctor representations, reference/pointer helpers, and free `foo(S&)`; it checks that constructors and self-referential typedefs round-trip.

## `sources/libabigail/tests/data/test-read-write/test22.xml`
Purpose: function/variable XML fixture without class complexity. It records `foo(char,long)->long`, variadic `bar`, `main`, and global `global`; this is a compact sample for primitive params, variadics, and source locations.

## `sources/libabigail/tests/data/test-read-write/test23.xml`
Purpose: same content class as `test22.xml` but with top-level `address-size='64'`. Integration role is ensuring address-size metadata round-trips independently of the function and variable contents.

## `sources/libabigail/tests/data/test-read-write/test24.xml`
Purpose: XML form of the `cpy` restrict-qualified function fixture. It explicitly decomposes `restrict` and `const` into qualified and pointer type nodes, making it useful for checking type graph normalization.

## `sources/libabigail/tests/data/test-read-write/test25.xml`
Purpose: array-heavy ABI XML sample matching the `S`-with-arrays shape. It covers fixed arrays, unknown-size arrays, multidimensional arrays, pointers to arrays, struct layout offsets, and a `const S&` parameter to `foo`; study note is the dense use of `subrange` metadata.

## `sources/libabigail/tests/data/test-read-write/test26.xml`
Purpose: combined `abi-corpus` sample with ELF symbol table plus ABI instruction subtree. It describes exported function `foo`, public/private struct types, and pointer relationships; study note is the mix of corpus-level symbol IDs with type-level references inside one file.

## `sources/libabigail/tests/data/test-read-write/test27.xml`
Purpose: corpus sample emphasizing function-pointer variables. `fn`, `fnptr0`, and `fnptr1` are paired with explicit `function-type` nodes and pointer wrappers, allowing tests of variable-to-function-type linkage and symbol-table integration.

## `sources/libabigail/tests/data/test-read-write/test28-without-std-fns-ref.xml`
Purpose: reference XML corpus for a `libtest24-drop-fns.so` extraction where user functions remain but a large standard-library ABI surface is still present. Key user-facing symbols are `foo` and `bar`; the rest of the file shows how much transitive std/wchar/locale machinery can appear in an unsuppressed or partially suppressed corpus.

## `sources/libabigail/tests/data/test-read-write/test28-without-std-fns.xml`
Purpose: alternate serialization of the same `test24-drop-fns` corpus, likely older/minimal format. It still includes large portions of std and libc declarations plus user `foo`/`bar`, so it is useful for compatibility/read-write tests across XML schema variants and suppression settings.

## `sources/libabigail/tests/data/test-read-write/test28-without-std-vars-ref.xml`
Purpose: reference corpus variant focused on suppressing standard-library variables rather than functions. Compared with the previous ref file, user functions `foo` and `bar` stay visible while much of the std type graph remains; study note is that suppression can target symbol classes without eliminating dependent type metadata.
