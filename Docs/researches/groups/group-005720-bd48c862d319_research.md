## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi.c`
- Purpose: broad ABI conformance test for Clang’s SystemZ C lowering, covering scalar returns/args, complex numbers, aggregates, float-like aggregates, transparent unions, and `__builtin_va_arg` expansion.
- Important symbols/config: `RUN:` matrix exercises `s390x-linux-gnu` across multiple CPUs, `+vector`, and both hard/soft float ABIs; `CHECK`, `HARD-FLOAT`, and `SOFT-FLOAT` prefixes distinguish calling convention expectations. Representative probes include `pass_*`, `va_*`, and many tiny structs/unions sized to trigger register vs indirect passing.
- Dependencies/integration: depends on `clang_cc1` emitting LLVM IR and `FileCheck` matching ABI details like `signext`, `sret`, `dead_on_return`, register save area offsets, and `__va_list_tag` field usage. It is effectively an executable spec for SystemZ ABI lowering in Clang CodeGen.
- Risks/study notes: very sensitive to ABI attribute spelling and IR canonicalization; many tests assert exact byte offsets for varargs (`reg_count`, overflow area, FPR vs GPR handling), so backend/frontend refactors can cause churn. The float-like aggregate block is especially important because alignment and hard/soft-float mode change whether a single-member struct is lowered as FP, integer, or indirect.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi.cpp`
- Purpose: C++ companion ABI test focused on record classification differences from C, especially float-like aggregates in classes and the effect of empty members/bases.
- Important symbols/config: `agg_float_class`, `agg_double_class`, `agg_float_cpp`, and the `empty`/`[[no_unique_address]]` variants check when a class remains homogeneous enough to use FP registers. `SOFT-FLOAT` verifies integer-register lowering under soft float.
- Dependencies/integration: uses C++ mangled names in `CHECK-LABEL` patterns, so it validates both ABI classification and name mangling shape. It complements `systemz-abi.c` by exercising C++-only layout semantics.
- Risks/study notes: the `[[no_unique_address]]` cases encode a subtle policy boundary: empty subobjects normally break homogeneity, but marked ones may be ignored except for arrays. If Clang record-layout or ABI classification rules shift, these are likely regression points.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm-02.c`
- Purpose: negative test ensuring Clang rejects inline asm when multiple outputs target the same hard register.
- Important symbols/config: `test_physreg_defs` binds local `l` to `r7` with `register ... __asm__("r7")`; `__asm__("" : "+r"(l), "=r"(l));` must trigger `error: multiple outputs to hard register: r7`.
- Dependencies/integration: requires `systemz-registered-target` and uses `not %clang_cc1` so the test passes only on compilation failure with the expected diagnostic.
- Risks/study notes: guards a front-end validation path rather than emitted IR. If hard-register operand conflict detection changes, this catches silent miscompilation risk.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm-03.c`
- Purpose: validates SystemZ inline-asm address constraint lowering for memory operands accepted by `lay`.
- Important symbols/config: globals `A`, `Idx`, `Addr`; functions `fun_BD12_*`, `fun_BDX12_*`, `fun_BD20_*`, `fun_BDX20_*` cover base+displacement and base+displacement+index forms using constraints `ZQ`, `ZR`, `ZS`, `ZT`, and generic `p`.
- Dependencies/integration: checks emitted IR asm constraints (`"=r,^ZQ"`, etc.) and pointer expressions like `&A[100]`, `&A[Idx + 1000]`. This ties Clang’s constraint parser to LLVM IR inline-asm constraint strings.
- Risks/study notes: these tests are narrow but important because address constraint misclassification can surface only in backend asm selection. The distinction between constant and indexed addresses is the core study point.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm.c`
- Purpose: coverage for SystemZ inline-asm operand classes across memory, immediates, FP registers, and hard-register tied operands.
- Important symbols/config: `test_store_*`/`test_load_*` check `m/Q/R/S/T`; `test_mI`, `test_dJa`, `test_rK`, `test_rL`, `test_M` exercise immediate/register constraints; `test_f16/f32/f64/f128` validate FP register class `f`; `test_physregs` ensures tied hard-register uses are emitted untied as `"={r7},{r7}"`.
- Dependencies/integration: depends on IR inline asm signatures and operand modifiers such as `elementtype(i32)` and proper scalar/FP return types. It touches frontend parsing plus LLVM inline asm lowering contracts.
- Risks/study notes: `test_f128` is notable because `long double` is materialized via loads/stores around an `fp128` asm call, unlike simpler scalar cases. `test_physregs` documents a backend constraint: TwoAddress cannot handle tied physreg uses.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-ppa2.c`
- Purpose: z/OS assembly-output test for PPA2 record bytes emitted by Clang for C vs C++.
- Important symbols/config: `RUN:` invokes `-S` for `s390x-ibm-zos` in C and C++; `CHECK-C` expects bytes `03 00 22 04`, while `CHECK-CXX` expects `03 01 22 04`. The label pattern allows multiple assembler naming variants.
- Dependencies/integration: checks textual assembly directives `DS`, `DC`, and `AD(CELQSTRT-...)`, so it validates target-specific object metadata emission rather than LLVM IR.
- Risks/study notes: fragile to assembler syntax formatting but intentionally tolerant on label spelling. The first two bytes are the semantic payload: language mode must alter the second byte.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/unaligned-symbols.c`
- Purpose: tests `-target-feature +/-unaligned-symbols` handling for external symbol alignment on SystemZ.
- Important symbols/config: `ExtUnal`, `ExtExplAlign*`, and locally defined `Aligned*` variants cover scalars, arrays, structs, packed structs, nested arrays, and a weak symbol. `ALIGNED` vs `UNALIGN` prefixes verify whether externs drop from ABI alignment 2 to alignment 1.
- Dependencies/integration: emitted LLVM global declarations and load alignments are the API surface here. Weak symbol `Weaksym` is checked at load sites because link-time replacement can change actual alignment.
- Risks/study notes: the distinction is conservative and target-specific: only external/unresolved symbols may become unaligned under the feature, while TU-local or explicitly aligned entities should retain normal ABI alignment. Weak handling is the highest-risk corner.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-00.c`
- Purpose: establishes that externally visible vector ABI use emits the `s390x-visible-vector-ABI` LLVM module flag and corresponding GNU attribute.
- Important symbols/config: `typedef ... v4i32`, external `bar(v4i32)`, local `foo()`. `MODFLAG` expects module flag value `1`; `ARCH10-ASM` vs `ARCH13-ASM` expect `.gnu_attribute 8, 1` and `8, 2`.
- Dependencies/integration: ties semantic vector exposure to both LLVM IR metadata and final assembly attributes, across CPU levels.
- Risks/study notes: this is the baseline for the subsequent `vec-abi-gnuattr-*` matrix. The asm attribute value varies by target CPU even though the module flag value here does not.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-01.c`
- Purpose: positive test that an external function returning a vector also exposes the visible vector ABI.
- Important symbols/config: external `v4i32 bar(void);`, `foo(v4i32 *Dst)` stores the returned vector; checks only for the module flag.
- Dependencies/integration: narrower than `00`, isolating vector return-value exposure rather than argument passing.
- Risks/study notes: useful to distinguish call-result ABI exposure from argument exposure; if only parameter scanning were implemented, this would regress.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-02.c`
- Purpose: negative control showing `-fzvector` alone does not emit the visible vector ABI flag.
- Important symbols/config: external `bar(int)` and scalar local `Var`; `CHECK-NOT` asserts absence of the module flag.
- Dependencies/integration: guards against over-eager flag emission when vector types are unused in externally relevant ways.
- Risks/study notes: baseline suppression test; if flag insertion becomes purely option-driven, this fails.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-03.c`
- Purpose: negative test that calling a local `static` function with vector argument does not by itself expose the ABI.
- Important symbols/config: `static void bar(v4i32 arg);`, `foo()` passes a vector local; `-Wno-undefined-internal` suppresses missing definition noise.
- Dependencies/integration: checks visibility analysis, not type support. The ABI marker should reflect externally visible interfaces only.
- Risks/study notes: important boundary case for whole-TU conservatism. Subsequent files show situations where static-only code still forces the flag when ABI can escape indirectly.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-03b.c`
- Purpose: positive test that narrow vectors (8-byte `v2i32`) still count as visible vector ABI exposure.
- Important symbols/config: external `bar(v2i32)`; `foo()` constructs and passes a narrow vector; expects module flag emission.
- Dependencies/integration: complements wide-vector tests by proving the trigger is vector-typed interface visibility, not just 16-byte vector width.
- Risks/study notes: easy place for implementation bugs if the detector special-cases only standard zVector widths.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-04.c`
- Purpose: positive test for ABI exposure through a global function pointer used inside a `static` function.
- Important symbols/config: global `void (*bar)(v4i32 Arg);`, local `static void foo()`, exported `fun()` calls `foo()`.
- Dependencies/integration: exposure analysis must inspect global pointer types, not only direct function declarations/definitions.
- Risks/study notes: demonstrates conservative escape analysis: indirect calls through globals are externally ABI-relevant even when the immediate caller is internal.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-05.c`
- Purpose: same pattern as `04`, but for vector return values through a global function pointer.
- Important symbols/config: global `v4i32 (*bar)(int);`, local `foo()` indexes returned vector, exported `fun()`.
- Dependencies/integration: requires type-walking through pointer-to-function return types.
- Risks/study notes: ensures return-type exposure is tracked through indirection, not just parameter lists.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-06.c`
- Purpose: positive test that passing a local function with vector signature to a global function exposes the vector ABI.
- Important symbols/config: `GlobFun(v4i32 (*f)(v4i32));`, local static `foo(v4i32)` returning its argument, exported `fun()` passes `foo`.
- Dependencies/integration: exposure detector must inspect function pointer arguments and address-taken local functions.
- Risks/study notes: this covers ABI escape by export of callable type rather than immediate call site use.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-07.c`
- Purpose: positive test for array-of-vector parameters.
- Important symbols/config: external `bar(v4i32 Arg[2]);`, local `Var[2]`, call in `foo()`.
- Dependencies/integration: requires decay/parameter-type handling to still notice embedded vector element types.
- Risks/study notes: catches shallow scanners that only inspect top-level parameter spellings.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-08.c`
- Purpose: positive test for structs containing vector members passed externally.
- Important symbols/config: `struct S { int A; v4i32 B; };`, external `bar(struct S)`, local aggregate init in `foo()`.
- Dependencies/integration: exposure logic must recurse into record fields.
- Risks/study notes: record traversal is a recurring theme; missing nested-field inspection would incorrectly suppress the flag.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-08b.c`
- Purpose: narrow-vector analogue of `08`, using an 8-byte vector inside a single-element struct.
- Important symbols/config: `typedef ... v2i32`, `struct S { v2i32 B; };`, external `bar(struct S)`.
- Dependencies/integration: combines nested-record scanning with non-16-byte vector widths.
- Risks/study notes: likely aimed at preventing an implementation that only checks wide vector records.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-09.c`
- Purpose: positive test that passing a vector argument to a varargs function exposes the vector ABI.
- Important symbols/config: `bar(int N, ...);`, `foo()` passes `Var` as variadic argument.
- Dependencies/integration: requires analysis of actual call operands, not just declared fixed parameters.
- Risks/study notes: varargs are a key ABI surface because classification affects `va_list` conventions; suppressing the flag here would be incorrect.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-09b.c`
- Purpose: narrow-vector counterpart to `09`.
- Important symbols/config: `v2i32` variadic argument passed to `bar(int, ...)`.
- Dependencies/integration: same varargs exposure path, but for 8-byte vectors.
- Risks/study notes: prevents width-sensitive gaps in varargs ABI exposure tracking.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-10.c`
- Purpose: negative control showing varargs calls without actual vector arguments should not emit the module flag.
- Important symbols/config: vector typedef exists but only scalar `int Var` is passed to `bar(int, ...)`.
- Dependencies/integration: distinguishes “vector type present in TU” from “vector ABI actually exposed”.
- Risks/study notes: important suppression case against purely syntactic scans.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-11.c`
- Purpose: positive test for vector varargs exposure through a global pointer-to-pointer-to-function.
- Important symbols/config: `void (**bar)(int N, ...);`, `(**bar)(0, Var);`.
- Dependencies/integration: type traversal must handle multiple pointer layers and variadic signatures.
- Risks/study notes: stresses indirection handling; useful against simplistic direct-call-only detectors.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-12.c`
- Purpose: positive test for vector varargs passed via a local function pointer parameter.
- Important symbols/config: `foo(void (*bar)(int, ...))` passes `v4i32 Var` to `(*bar)(0, Var)`.
- Dependencies/integration: ABI exposure analysis must inspect function pointer parameter types and call operands within exported functions.
- Risks/study notes: unlike global-pointer tests, this one proves local values can still expose ABI when the surrounding function is externally visible.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-13.c`
- Purpose: positive test that even static-to-static varargs vector passing can expose ABI, because the `va_list` may escape onward.
- Important symbols/config: `static int bar(int N, ...);`, local `foo()` passes vector, exported `fun()` calls `foo()`.
- Dependencies/integration: contrasts with `03`; direct static vector calls are safe, but static varargs vector use is treated conservatively as ABI-visible.
- Risks/study notes: this codifies a conservative rule around `va_list` propagation. It is an important semantic exception.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-14.c`
- Purpose: positive test that `va_arg` on a vector type exposes the vector ABI.
- Important symbols/config: includes `<stdarg.h>`; `bar(va_list vl)` returns `va_arg(vl, vector int)[0]`; exported `foo(va_list)` forwards to `bar`.
- Dependencies/integration: requires analysis of varargs access sites, not just declarations/calls.
- Risks/study notes: another conservative ABI-leak case; using vector `va_arg` reveals dependence on vector varargs layout.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-15.c`
- Purpose: positive test for a globally visible function definition taking a vector argument.
- Important symbols/config: `fun(v4i32 Arg, v4i32 *Dst)` stores the argument; module flag must be present.
- Dependencies/integration: simplest direct-definition case, serving as core positive signal.
- Risks/study notes: baseline exported-function case; useful anchor when debugging broader flag emission logic.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-16.c`
- Purpose: positive test for a globally visible function returning a vector.
- Important symbols/config: `v4i32 fun(int v)` builds a splat-like vector and returns it.
- Dependencies/integration: complements `15` by checking return-type exposure in function definitions.
- Risks/study notes: return-value ABI classification is distinct from parameter classification; this keeps both covered.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-17.c`
- Purpose: positive test that a globally visible vector variable alone exposes the vector ABI.
- Important symbols/config: `v4i32 Var;` with module-flag check only.
- Dependencies/integration: shows detection is not limited to functions; global data types matter too.
- Risks/study notes: broadens ABI exposure concept to externally visible object layout/storage.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-17b.c`
- Purpose: positive test that a global function pointer using a narrow vector argument exposes the ABI.
- Important symbols/config: `void (*bar)(v2i32 Arg);`.
- Dependencies/integration: combines global-object exposure with narrow-vector and function-pointer typing.
- Risks/study notes: another guard against width-specific omissions.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-18.c`
- Purpose: positive test for a globally visible array of structs containing vector members.
- Important symbols/config: `struct S { int i; v4i32 Var; }; struct S Arr[16];`.
- Dependencies/integration: requires recursive type scanning through array -> struct -> vector member.
- Risks/study notes: deep type-walk coverage; easy place for “stop at array” bugs.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-19.c`
- Purpose: positive test for globally visible structs containing arrays of function pointers returning vectors.
- Important symbols/config: `struct S { int i; v4i32 (*funcptr[4])(int); }; struct S Arr[16];`.
- Dependencies/integration: one of the richest recursive cases: array -> struct -> array -> function pointer -> vector return.
- Risks/study notes: high-value regression test for type-recursion completeness.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-20.cpp`
- Purpose: C++ positive test that a globally visible object with an inherited vector member exposes the ABI.
- Important symbols/config: `Base` contains protected `v4i32 v`; `C` derives from `Base`, initializes `v` in constructor, and global `C Obj;` triggers the flag.
- Dependencies/integration: validates C++ class/base traversal rather than plain C struct fields.
- Risks/study notes: important for C++ object graphs; if only direct class fields were scanned, inherited vector state would be missed.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-21.c`
- Purpose: positive test for a globally visible struct with zero-length vector array member.
- Important symbols/config: `struct S { int A; v4i32 B[0]; } s;`.
- Dependencies/integration: detector must treat flexible/zero-length vector storage as ABI-relevant.
- Risks/study notes: array length zero is a classic edge case for type walkers.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-22.c`
- Purpose: positive test for a global pointer to vector, treated conservatively as ABI exposure.
- Important symbols/config: `v4i32 *VecPtr;` plus comment explaining unused pointers are still flagged.
- Dependencies/integration: encodes the project’s conservative policy when pointer dereference/use cannot be proven.
- Risks/study notes: this is deliberately over-approximate; useful when interpreting unexpected module-flag emission.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-23.c`
- Purpose: positive test for external vector variable use, also ensuring the module flag is emitted only once.
- Important symbols/config: `extern v4i32 Var;`, static helpers `foo` and `bar` each update `Var`, exported `fun1`/`fun2`.
- Dependencies/integration: checks deduplicated module-flag insertion under multiple exposure sites.
- Risks/study notes: the “only once” requirement matters because duplicate module flags are an IR error.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-24.c`
- Purpose: negative stress test showing many vector-related constructs do not count as visible-vector-ABI exposure.
- Important symbols/config: allowed non-trigger cases include scalar `va_arg`, unused global vector function declaration, local static vector function `foo`, globally visible narrow vector variable `NarrowVecVar`, narrow vector parameters in `bar`, and wide vectors (`v8i32`) passed/returned indirectly plus single-element struct wrapping `v8i32`.
- Dependencies/integration: this is the main boundary-definition file for the vector ABI detector under `-fzvector`.
- Risks/study notes: especially important are the exclusions: wide vectors lowered via hidden pointers and narrow globally visible vectors under 16 bytes in certain contexts are not considered ABI-visible here. This file should be read together with the positive suite to understand exact policy.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-alignment.c`
- Purpose: z/OS layout and alignment regression test covering globals, bit-fields, zero-width bit-fields, `aligned`, `packed`, pragmas, flexible arrays, `__int128_t`, and unions.
- Important symbols/config: `DECL` checks global alignment differences between `static` and non-static aligned variables (`v0`/`v1`, `v2`/`v3`); `CHECK` uses `-fdump-record-layouts` for structs `s0`-`s12` and unions `u0`-`u3`.
- Dependencies/integration: exercises Clang record-layout code and z/OS-specific alignment policy, with outputs consumed from both LLVM IR and record-layout dumps.
- Risks/study notes: `v0`/`v2` being emitted with align 16 despite `aligned(32)` suggests target/linkage-specific capping for statics, while extern-visible versions retain 32. Zero-width bit-field handling and packed unions are the other subtle areas.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-definitions.c`
- Purpose: verifies how `__ptr32` declarations are represented on z/OS versus Linux with `-fzos-extensions`.
- Important symbols/config: `ptr32_declarations()` allocates locals `p1`-`p9` spanning different placements of `__ptr32` across pointer levels. `PTR32-ZOS` expects `ptr addrspace(1)` and 4-byte alignment for true 31-bit pointers; Linux checks confirm no addrspace lowering and ordinary `ptr` allocas.
- Dependencies/integration: validates frontend type lowering into LLVM address spaces, which is foundational for later mixed-pointer arithmetic and casts.
- Risks/study notes: placement of `__ptr32` binds to a specific pointer level, not the pointee type. This file is a compact map of that grammar.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-malloc.c`
- Purpose: optimization-oriented sanity tests for `__malloc31` allocations used through both `__ptr32` and normal pointers.
- Important symbols/config: `test_1` through `test_4` check looped loads/stores, assignment between pointer widths, mutation through aliased pointers, and equality comparisons; all are validated by optimized constant/summary returns.
- Dependencies/integration: depends on z/OS `__ptr32` lowering plus optimizer reasoning over addrspace casts and aliasing from `__malloc31`.
- Risks/study notes: the tests mostly assert semantic equivalence rather than exact casts. If address-space casts inhibit optimization or alias analysis, these constant-return expectations would fail.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-sizeof.c`
- Purpose: record-layout test for structure/union size and padding differences involving `__ptr32` fields on z/OS vs Linux `-fzos-extensions`.
- Important symbols/config: `s1` shows z/OS packing a 4-byte `__ptr32` at offset 12 vs Linux placing it at 16; `s2` is regular 64-bit pointer baseline; packed `s3` and packed unions `u2`/`u3` stress alignment suppression.
- Dependencies/integration: relies on `-fdump-record-layouts`, so it validates frontend AST/ABI layout, not generated code.
- Risks/study notes: the major takeaway is that z/OS gives `__ptr32` genuine 4-byte size/layout effects, while Linux extension mode largely keeps 64-bit layout except where target semantics explicitly differ. Packed unions with mixed pointer sizes are another likely bug source.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes.c`
- Purpose: extensive z/OS mixed-pointer-size codegen test covering implicit/explicit casts, indexing through nested `__ptr32` pointer graphs, low-memory system-structure access, `sizeof`, function pointers, and scalar loads through converted pointers.
- Important symbols/config: `struct Foo` mixes `p32`, `p64`, `cp64`; `ptr32_to_ptr`, `ptr_to_ptr32`, and `ptr32_to_ptr32` check when `addrspacecast` is required or forbidden. `test_indexing*`, `test_misc*`, `get_processor_count`, `get_sizes_ptr32`, `host_cpu` validate real pointer arithmetic patterns and that `__ptr32` function pointers are 4 bytes.
- Dependencies/integration: deeply tied to LLVM address-space modeling (`ptr addrspace(1)`), `getelementptr` index width differences (`i32` for 31-bit memory paths vs `i64` for normal pointers), and optimizer simplification on z/OS.
- Risks/study notes: this is the highest-value mixed-pointer file because it encodes many semantics at once: cast insertion, pointer-size-dependent `sizeof`, and chained dereferences through PSA/CVT-like absolute addresses. The repeated constants and memory walks suggest ABI/runtime-structure assumptions that would break if `__ptr32` lowering changes.


