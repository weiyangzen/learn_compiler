## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_23.cpp`
- Purpose: regression test for Clang OpenMP target-map codegen on nested struct fields, pointer members, array sections, and multi-level attachment chains. It validates how `map(...)` clauses lower into base-pointer/pointer/size/map-type tables for many explicit member expressions.
- Important symbols/configuration: `SA`, `SB`, `SC`; `explicit_maps_struct_fields(int)`; many `Region XX` blocks; `CK24`/`CK24-32`/`CK24-64` check prefixes; repeated `-fopenmp`, `-fopenmp-version=45/50`, PCH, and SIMD-only runs. `SIZE##`/`MTYPE##` constants encode expected mapping sizes and flags such as `TO`, `FROM`, `ATTACH`, `ALLOC`, `MEMBER_OF`, `IMPLICIT`, `PARAM`.
- Dependencies: depends on Clang `-emit-llvm` output shape, `__tgt_target_kernel` call formation, LLVM `FileCheck`, and target ABI differences between 32-bit i386 and 64-bit powerpc64le for pointer size/layout.
- Integration role: covers a broad slice of the OpenMP lowering path for member-access map expressions like `p->s.s.a`, `p->b[:5]`, `p->s.sp[3]->a`, and `p->p->p->p->a`, ensuring the mapper builds correct GEP chains and attachment entries.
- Risks: very brittle to IR naming/layout changes, target data layout changes, or map-flag encoding changes; the test hard-codes many offsets and sizes, so benign refactors in codegen can require large updates.
- Study notes: compare regions by pattern: direct scalar member map, nested aggregate member map, array-section map with extra size slot, and pointer-chase map with implicit base entry plus attach entry. Regions 17/19/20/21/24 are especially useful for understanding deep pointer attachment lowering.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_24.cpp`
- Purpose: tests explicit target mapping when the mapped variable is captured and mutated inside an inner lambda within the target region.
- Important symbols/configuration: template `CC<X, T>` with members `A`, `B`; method `foo(T arg)`; `explicit_maps_with_inner_lambda(int)`; regions mapping `A` and `arg`; helper capture aggregate types `[[CA00]]` and `[[CA01]]`; `CK25` prefixes plus 32/64-bit, OpenMP 4.5/5.0, PCH, and SIMD-only coverage.
- Dependencies: depends on Clang’s lambda capture lowering and target outlined function generation, plus `__tgt_target_kernel` and `FileCheck`.
- Integration role: verifies that a mapped variable passed to the outlined target function is then re-captured correctly into a lambda closure object and that the lambda call operates on the mapped storage.
- Risks: sensitive to lambda ABI/lowering details and closure layout; small capture-lowering refactors can invalidate checks even if semantics stay correct.
- Study notes: the key check is not just map-table formation, but the post-outline flow: target entry receives pointer, stores it into a local, writes it into the lambda capture object, then calls the lambda body.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_25.cpp`
- Purpose: validates mapping of class members used inside `#pragma omp target` regions nested within an `omp parallel` where some members are `firstprivate` and others `private`.
- Important symbols/configuration: `struct CC` with `fA`, `fB` references, `pA`, `pB`; constructor launches `#pragma omp parallel firstprivate(fA,fB) private(pA,pB)` and then four target regions mapping each member separately; `CK26` prefixes and parallel-runtime check via `__kmpc_fork_call`.
- Dependencies: depends on both OpenMP host parallel lowering and target offload lowering, especially use of the privatized instance pointer passed into target outlined functions.
- Integration role: ensures target mapping inside a parallel-private context uses the private/firstprivate instance, not the original object, for both scalar and reference members.
- Risks: checks are tightly coupled to private object representation and pointer plumbing; changes in how parallel privatization is represented could break many expectations.
- Study notes: all four regions have the same structural pattern; the differentiator is whether the member access becomes integer or float loads/stores. The post-region checks explicitly confirm the target outlined function dereferences the privatized object pointer.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_26.cpp`
- Purpose: exercises zero-length array sections and `private`/`firstprivate` target clauses for pointers, scalars, and arrays.
- Important symbols/configuration: `zero_size_section_and_private_maps(int ii)`; regions for implicit pointer mapping, `map(pa[:0])`, `map(pa[0:0])`, `map(pa[ii:0])`, plus `private`/`firstprivate` for `pvtPtr`, `pvtScl`, and `pvtArr`; `CK27` prefixes; explicit `FIXME` notes an apparent bug in implicit pointer mapping semantics.
- Dependencies: depends on target map-table construction, zero-size section lowering, host variable capture semantics for `firstprivate`, and `FileCheck`.
- Integration role: guards corner cases where a map entry exists with size zero but still requires pointer attachment metadata, and where non-mapped `private` variables should not create runtime map traffic.
- Risks: semantic edge cases are easy to regress; the embedded `FIXME` signals known uncertainty, so future behavior changes may require both implementation and test updates.
- Study notes: contrast `private(...)` regions, which pass `ptr null`, with `firstprivate(...)` regions, which materialize a capture/mapping entry. Regions 01-03 are the main reference for zero-length shaped pointer sections.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_27.cpp`
- Purpose: verifies mapping of pointer references (`int *&`) both as a scalar reference and as an attached array section.
- Important symbols/configuration: `explicit_maps_pointer_references(int *p)`; local alias `int *&a = p`; region 00 `map(a)` and region 01 `map(a[2:100])`; `CK28` prefixes with size/type checks.
- Dependencies: depends on reference lowering in Clang IR, OpenMP pointer attachment semantics, and ABI-dependent pointer sizes.
- Integration role: checks that a C++ reference-to-pointer is treated as a reference to the pointer object, then dereferenced correctly when building target base/pointer entries and section starts.
- Risks: reference lowering and attachment handling are both fragile areas; the checks assume a specific load chain through the reference storage.
- Study notes: region 00 is the minimal “reference to pointer as scalar” case; region 01 adds the more interesting attach pattern where the map base is the pointee base and the attached pointer object remains separately represented.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_28.cpp`
- Purpose: covers member pointer references inside nested structs/classes, especially `T*&` fields accessed through `this`, member pointers, and reference members.
- Important symbols/configuration: `SSA` has `double *p` and `double *&pr`; `SSB` has `SSA *p` and `SSA *&pr`; `SSB::foo()` contains three target regions mapping `p->pr[:10]`, `pr->p[:10]`, and `pr->pr[:10]`; `CK29` prefixes.
- Dependencies: depends on C++ reference-member layout, `this` capture lowering, nested load/GEP chains, and OpenMP attach map generation.
- Integration role: exercises complex member access paths that mix owning pointers and reference-to-pointer members inside a method context where `this` is implicitly mapped.
- Risks: extremely layout-sensitive and easy to break with codegen cleanup because checks encode precise dereference sequences through `this`, `p`, and `pr`.
- Study notes: each region shares the same high-level map-table pattern: implicit `this`, a pointee array section, and an attach entry. The main difference is which chain of loads leads to the final `double*`.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_29.cpp`
- Purpose: tests deep-copy mapping for a derived struct containing pointer members both in the derived type and in its base subobject.
- Important symbols/configuration: `Base` with `ptrBase`, `valBase`, `ptrBase1`; derived `StructWithPtr`; `map_with_deep_copy()` uses `#pragma omp target map(s, s.ptr1[0:1], s.ptrBase1[0:1])`; `CK30` prefixes define expected six-entry map tables.
- Dependencies: depends on C++ inheritance layout, base-subobject GEPs, and OpenMP deep-copy style attachment entries for explicit pointee maps combined with aggregate mapping.
- Integration role: ensures Clang emits both the aggregate `s` map entry and separate explicit pointer-member mappings for `s.ptr1` and inherited `s.ptrBase1`, each with matching attach entries.
- Risks: target-ABI layout or inheritance-lowering changes can shift offsets; deep-copy map table order is also easy to perturb.
- Study notes: this file is a compact inheritance-focused counterpart to the larger struct-field suite in `_23.cpp`; pay attention to how derived-member and base-member pointer fields are handled symmetrically.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_30.cpp`
- Purpose: validates newer map-type modifiers `close` and `always close` on a simple scalar `tofrom` map.
- Important symbols/configuration: `explicit_maps_single(int ii)` with two target regions: `map(close, tofrom: a)` and `map(always close tofrom: a)`; `CK31` prefixes check map-type constants `1059` and `1063`.
- Dependencies: depends on map-type flag encoding in Clang/OpenMP runtime lowering and basic scalar capture.
- Integration role: acts as a focused regression test for correct bitwise composition of map flags rather than complex address computation.
- Risks: mostly brittle to flag renumbering or encoding changes; otherwise low structural complexity.
- Study notes: this is a minimal “flag-only” test. Use it to isolate meaning of `close` and `always` without noise from pointers or structs.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_31.cpp`
- Purpose: tests `present` interaction with mixed struct-member mappings, including whether a containing struct entry inherits `present` when some members use it, and with `always close present`.
- Important symbols/configuration: macro variants `USE` vs no `USE`; `CK31A` prefixes; `struct ST { int i; int j; }`; `explicit_maps_single(int ii)` with a complex multi-clause map over `st1`, `st2`, and scalar `a`; second region uses `map(always close present tofrom : a)`.
- Dependencies: depends on map-type flag encoding, struct-member `MEMBER_OF_n` entries, and dead-code-sensitive outlined function signatures (`USE` controls whether mapped values are actually consumed).
- Integration role: checks metadata generation more than dataflow, ensuring `present` propagates into target-param aggregate entries and coexists with `tofrom`, `always`, and `close`.
- Risks: heavily encoded constants and `USE`/`NOUSE` bifurcation make this brittle; even small changes in whether unused captures are elided can alter expected calls.
- Study notes: region 00 is the main case. It shows a containing struct entry with zero size plus member entries carrying different flag sets. Compare `CK31A-USE` and `CK31A-NOUSE` to see how actual use changes the outlined call signature but not the map table shape.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_32.cpp`
- Purpose: similar to `_31.cpp`, but scoped to a member function and `this`, testing `present` on individual members of the current object.
- Important symbols/configuration: `struct ST { int i; int j; void test_present_members(); }`; region uses `map(tofrom: i) map(present, tofrom: j)`; `CK31B` prefixes and `USE`/`NOUSE` variants.
- Dependencies: depends on implicit `this` handling, struct-member mapping relative to `this`, and map-flag propagation for `present`.
- Integration role: verifies that when mapping members of an object inside a method, the synthetic aggregate entry for `this` picks up `present` appropriately even though only one field is explicitly marked.
- Risks: sensitive to `this` capture treatment and dead-use elimination. The test expects different outlined-call signatures depending on whether code under `#ifdef USE` touches the mapped members.
- Study notes: the map table is smaller than `_31.cpp`, so this is the cleaner file for learning how `present` affects a method-local member map.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_33.cpp`
- Purpose: tests array shaping syntax in `map` clauses, where a raw pointer is temporarily viewed as a multidimensional array with runtime extents.
- Important symbols/configuration: `array_shaping(float *f, int sa)`; region 01 maps `([3][sa][4])f` with `to`; region 02 maps `([sa][5])f` with `from`; `CK32` prefixes check dynamically computed byte sizes and distinguish `MTYPE_TO` vs `MTYPE_FROM`.
- Dependencies: depends on Clang’s VLA-style extent computation in C++ OpenMP mapping, integer-width differences between 32-bit and 64-bit targets, and pointer attachment lowering.
- Integration role: ensures shaped-array syntax drives the correct runtime size calculation and still produces the standard pointer-plus-attach map table.
- Risks: dynamic size arithmetic is architecture-sensitive; integer-extension details are explicitly checked and may change with IR canonicalization.
- Study notes: this file is primarily about `size` computation, not map topology. Region 01 multiplies `3 * sa * 4 * sizeof(float)`; region 02 multiplies `sa * 5 * sizeof(float)`.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_34.cpp`
- Purpose: validates default mapper expansion on a class member during `map(to: s)` and `map(from: s)` for a class `S` containing a `C` with a declared mapper.
- Important symbols/configuration: `class C { int a; double *b; };`, `#pragma omp declare mapper(C s) map(s.a, s.b[0:2])`; `class S` with fields `a`, `c`, `b`; `default_mapper()` emits one `to` and one `from` target region; `CK34` prefixes check size tables and mapper-function table entries.
- Dependencies: depends on declared-mapper support, class layout, mapping-function pointer arrays, and target map decomposition around a subobject with a custom mapper.
- Integration role: confirms that mapping `s` triggers decomposition into explicit ranges around `s.c`, plus an implicit mapper invocation for `c` via the mapper-function slot.
- Risks: highly coupled to object layout and mapper expansion order; private members in `S` mean field offsets matter even though semantics are unchanged.
- Study notes: focus on the four logical entries: whole-object target param, prefix before `c`, suffix after `c`, and `c` itself with a mapper function pointer. The `to` and `from` cases mirror each other with different flags.

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_35.cpp`
- Purpose: tests mapping of a reference data member both as part of the containing object and as an explicit map item.
- Important symbols/configuration: `class S { int a; double &b; }`; `ref_map()` has `#pragma omp target map(to: s, s.b)` and `#pragma omp target map(from: s.b)`; `CK35` prefixes check `PTR_AND_OBJ` map flags and size tables.
- Dependencies: depends on reference-member representation as an underlying pointer, class layout, and OpenMP handling of reference objects versus plain object fields.
- Integration role: ensures the containing-object map covers object storage boundaries correctly, while explicit `s.b` maps use reference-dereference semantics and the `PTR_AND_OBJ` flag instead of ordinary attach handling.
- Risks: reference lowering is ABI-sensitive and easy to regress; these checks assume the reference member is materialized as a stored pointer loaded before mapping.
- Study notes: compare the two pragmas. `map(to: s, s.b)` includes both whole-object coverage and explicit referenced object mapping; `map(from: s.b)` isolates the reference-member case and is the simpler baseline for understanding `PTR_AND_OBJ`.
