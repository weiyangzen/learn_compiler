## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-for-pointers.c`
- Purpose: CodeGen regression test for pointer fields annotated with `__counted_by__` and `__sized_by__`, checking both sanitizer insertion and `__builtin_dynamic_object_size` lowering.
- Important symbols/configuration: `WITH_ATTRS` gates `__counted_by`/`__sized_by`; `__bdos(P)` wraps `__builtin_dynamic_object_size(P, 0)`; `annotated_ptr`, `annotated_sized_ptr`, and `pr151236_struct` are the core layouts. Runs use `-fexperimental-late-parse-attributes`, `-fstrict-flex-arrays=3`, and optional `-fsanitize=array-bounds,object-size,local-bounds`.
- Dependencies: Expected IR relies on UBSan handlers like `__ubsan_handle_out_of_bounds_abort`, LLVM intrinsics like `llvm.smax.*`, and TBAA metadata. The test is entirely driven by `%clang_cc1` plus `FileCheck`.
- Integration role: Exercises how Clang propagates counted/sized metadata through direct indexing (`test1`), casted pointer arithmetic (`test2`, `test5`, `test7`), repeated address-of/deref forms (`test3`), and dynamic size queries from interior pointers (`test6`, `test9`, `test10`).
- Risks: This area is sensitive to canonicalization changes. Casts through `char *`, pointer decay, negative count handling, and small counter types (`short a_count`) can silently change dynamic-size reasoning or sanitizer coverage.
- Study notes: The visible pattern is that annotated cases produce bounds checks and size expressions derived from the count field, while unannotated cases usually collapse to `-1`/unknown size. The test also checks that some syntactic rewrites preserve annotation knowledge, while others intentionally break it.

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-pr110385.c`
- Purpose: Regression test for issue `#110385`, covering `counted_by(length)` on a flexible array reached through both a pointer member and an embedded subobject.
- Important symbols/configuration: `struct variable` has `short array[] __attribute__((counted_by(length)))`; `init` is declared with `pass_dynamic_object_size(0)` so CodeGen must synthesize the size argument when `array` is passed.
- Dependencies: Uses `%clang_cc1 -emit-llvm -O2` and `FileCheck`; expected IR loads `length`, sign-extends it, scales by element size `2`, and passes that byte count into `init`.
- Integration role: `test1` verifies chained access through `bucket.growable->array`; `test2` verifies the same computation for inline storage in `bucket2.growable.array`.
- Risks: Bugs here would break dynamic object size propagation across member access chains or fail to compute the flexible-array offset correctly for embedded structs versus pointers.
- Study notes: The core invariant is that the count field is loaded from offset `8` in `variable`, the array base is at offset `12`, and negative lengths are clamped to zero-sized results via `select`.

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-pr88931.c`
- Purpose: C regression test for `counted_by` on a nested flexible array and for a case where the argument to `init` is not the annotated array itself.
- Important symbols/configuration: `struct foo::bar` contains `int count; int array[] __attribute__((counted_by(count)));`; `init` again uses `pass_dynamic_object_size(0)`.
- Dependencies: Expected IR scales count by `4` for `int` elements and passes that to `init`. The second case expects `-1`, meaning no usable dynamic-size fact was derived.
- Integration role: `test1` is the positive case for `init(p->array)`; `test2` proves Clang should not infer array bounds when the whole enclosing `struct bux *` is passed instead.
- Risks: Easy place for over-aggressive propagation. If the compiler treats the enclosing object as if it were the counted array, it would fabricate an invalid dynamic size.
- Study notes: This file is small but clarifies the boundary: only the annotated member access gets special lowering, not arbitrary enclosing objects.

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-pr88931.cpp`
- Purpose: C++ regression test ensuring constructor code that passes a flexible array member to a `pass_dynamic_object_size` parameter still degrades safely when no count metadata exists.
- Important symbols/configuration: `foo::bar` declares `int array[];` with a constructor that calls `init(array)`. There is no `counted_by` attribute here.
- Dependencies: `%clang_cc1` emits LLVM IR and `FileCheck` expects the constructor to pass `-1` as the dynamic object size.
- Integration role: Confirms the C++ method/constructor path uses the same dynamic-size plumbing as C function calls, without inventing bounds for an unannotated flexible array.
- Risks: Constructor lowering and implicit `this` handling can diverge from plain C member access. A regression here would typically show up as a bogus positive size.
- Study notes: The `dereferenceable(1)` on `this` in the expected IR reflects minimal object knowledge, not flexible-array extent knowledge.

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-void-ptr-gnu.c`
- Purpose: GNU C mode test for `counted_by`/`sized_by` on `void *`, validating that `void` arithmetic is treated as byte-based.
- Important symbols/configuration: `__counted_by` and `__sized_by` macros annotate `void *buf`; the run line uses `-std=gnu11`, which matters because `void *` arithmetic is a GNU extension.
- Dependencies: Expected IR uses `llvm.smax.i32` and zero-extension for nonnegative byte counts; pointer arithmetic is checked via `getelementptr inbounds i8`.
- Integration role: `test_counted_by_void` and `test_sized_by_void` verify that the dynamic size equals the raw count/size field, while `test_counted_by_int` shows the contrasting `count * sizeof(int)` behavior. `test_void_ptr_arithmetic` verifies byte-step GEP lowering.
- Risks: Frontend size rules for `void *` are mode-dependent. If GNU-mode byte semantics are lost, both dynamic-size results and pointer arithmetic ABI would change.
- Study notes: This file is a compact semantic contrast test: `void *` uses byte counts, typed pointers use scaled counts.

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by.c`
- Purpose: Comprehensive CodeGen and sanitizer test matrix for `counted_by` on flexible arrays, `__builtin_dynamic_object_size`, interior pointers, casts, unions, globals, compound literals, nested indirection, and negative/invalid cases.
- Important symbols/configuration: `COUNTED_BY` toggles the attribute macro; `__bdos(P)` wraps `__builtin_dynamic_object_size(P, 0)`; key layouts are `annotated`, `union_of_fams`, `anon_struct`, `tests_foo`, `annotated_with_array`, and other targeted reproducer structs. Runs combine `-fstrict-flex-arrays=3` with and without UBSan/object-size sanitizers.
- Dependencies: Heavy reliance on `%clang_cc1`, `FileCheck`, UBSan entry points (`__ubsan_handle_out_of_bounds_abort`, `__ubsan_handle_type_mismatch_v1_abort`), LLVM intrinsics (`llvm.smax.*`, `llvm.memcpy`, lifetime intrinsics), and explicit TBAA metadata checks.
- Integration role: Early tests validate the core contract: annotated flexible arrays produce bounds checks and computable dynamic sizes, while unannotated builds often return `-1`. Later tests stress propagation through casts, nested struct/union members, multidimensional indexing, pointer chains, generic expressions, and invalid forms that should deliberately fall back or trap.
- Risks: This is a broad regression surface. Small changes in Sema canonicalization, CFG simplification, sanitizer insertion order, or dynamic-size modeling can break dozens of expected IR details. The file also documents intentionally unsupported cases such as pointer arithmetic with side effects, arrays of flexible-array structs, and unsafe reinterpretations.
- Study notes: The most useful reading strategy is by theme: `test1`-`test11` cover direct FAM access and `bdos`; `test12`-`test19` cover globals/compound literals/reproducer bugs; `test20`-`test35` focus on unsupported transformations, nested pointers, and structural edge cases; `test36`-`test40` cover global state, comma expressions, negative counts, and forward-declaration robustness.

## `sources/llvm-project/clang/test/CodeGen/attr-cpuspecific-avx-abi.c`
- Purpose: Verifies that command-line target features remain active for `cpu_specific` multiversioning and prevent ABI mismatches for AVX vector returns.
- Important symbols/configuration: `__m256d` is a 32-byte vector type; the run line enables `-target-feature +avx`. `foo` has `cpu_specific(generic)` and `cpu_specific(core_4th_gen_avx)` variants, with a `cpu_dispatch` declaration on `foo_pd64x4`.
- Dependencies: IR checks focus on per-version function names (`.A`, `.V`) and emitted `"target-features"` / `"tune-cpu"` attributes.
- Integration role: Confirms the generic variant still carries `+avx` from the command line, while the tuned variant adds the broader `core_4th_gen_avx` feature set.
- Risks: If command-line features were dropped when specializing for a CPU, the vector return ABI could become invalid or cause frontend rejection.
- Study notes: The essential point is attribute composition, not dispatch logic: `cpu_specific(generic)` does not mean “strip explicit target features.”

## `sources/llvm-project/clang/test/CodeGen/attr-cpuspecific-renaming.cpp`
- Purpose: C++ test for symbol naming and resolver generation for member-function multiversioning on ELF and Windows targets.
- Important symbols/configuration: `S1::mv` and `S2::mv` are declared/defined with different orderings of `cpu_dispatch` and `cpu_specific`; checks cover resolver symbols, IFUNCs on ELF, COMDAT on Windows, and suffixed implementations (`.A`, `.S`).
- Dependencies: `%clang_cc1` emits LLVM IR with debug info enabled; `FileCheck` uses both `LIN` and `WIN` prefixes to distinguish platform behavior.
- Integration role: Ensures member-function renaming is stable regardless of declaration order, and that dispatch declarations correctly bind to the specialized bodies.
- Risks: C++ name mangling plus multiversion suffixing is easy to get wrong. Reordering declarations previously risks duplicate symbols, lost resolvers, or incorrect exported names.
- Study notes: `S1` and `S2` are symmetric but intentionally ordered differently, so the file is mainly a naming/registration regression harness.

## `sources/llvm-project/clang/test/CodeGen/attr-cpuspecific.c`
- Purpose: Main C multiversioning test for `cpu_specific` / `cpu_dispatch`, covering resolver emission, platform-specific lowering, feature ordering, generic fallbacks, parameters/returns, repeated uses, and several past crash/regression scenarios.
- Important symbols/configuration: `ATTR(X)` abstracts GNU vs MSVC spelling; numerous functions exercise single-version, multi-version, shared-attribute, dispatch-before-definition, generic fallback, and parameterized-returning cases. Linux/macOS expect IFUNC aliases/resolvers; Windows expects wrapper functions in COMDAT.
- Dependencies: IR checks reference `__cpu_indicator_init`, `@__cpu_model`, `llvm.trap`, and emitted `"target-features"` / `"tune-cpu"` attributes for CPUs like `ivybridge`, `knl`, `atom`, and `pentium`.
- Integration role: Validates the full codegen contract for x86 function multiversioning: specialized implementations get suffixes (`.S`, `.Z`, `.O`, `.B`, `.A`), dispatch declarations synthesize resolvers, and call sites route through aliases/wrappers correctly on each platform.
- Risks: This code path is highly ABI-sensitive. Regressions can affect resolver ordering, fallback behavior when `generic` is present or absent, musttail preservation on Windows, or duplicate/late declarations such as the crash noted around repeated use of `CpuSpecificNoDispatch`.
- Study notes: The file is best read in slices: early tests establish basic resolver patterns; middle tests cover use-before/after-dispatch ordering and call-site rewriting; later tests validate parameter forwarding, generic suppression rules, and emitted target feature sets.

## `sources/llvm-project/clang/test/CodeGen/attr-disable-sanitizer-instrumentation.c`
- Purpose: Minimal attribute-presence test for `disable_sanitizer_instrumentation`.
- Important symbols/configuration: `t1` is annotated and should carry the LLVM function attribute; `t2` is unannotated and should not.
- Dependencies: `%clang_cc1` emits LLVM IR with limited debug info; `FileCheck` only inspects attribute presence/absence.
- Integration role: Serves as a smoke test that the frontend maps the source attribute onto the IR function attribute exactly where requested.
- Risks: Very small surface, but a regression here would disable an important opt-out mechanism used by sanitizer-sensitive runtime/helper code.
- Study notes: This is a direct attribute-lowering check, not a behavioral sanitizer test.
