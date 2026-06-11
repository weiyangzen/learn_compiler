## `sources/llvm-project/clang/test/CIR/CodeGen/atomic.c`
Purpose: exhaustive CIR codegen regression test for C11/GNU atomic builtins, covering direct `_Atomic` objects, `__atomic_*`, `__c11_atomic_*`, legacy `__sync_*`, dynamic memory orders, compare-exchange weak/strong selection, pointer/floating-point atomics, and newer `uinc_wrap`/`udec_wrap`.

- Configuration: runs `clang_cc1` for CIR emission, CIR-to-LLVM emission, and normal LLVM emission on `x86_64-unknown-linux-gnu`; `FileCheck` prefixes are `CIR`, `LLVM`, and `OGCG`.
- Important symbols: globals `g1/g2`; simple setup functions `f1`..`f4`; ordering tests `load`, `store`, `c11_load`, `c11_store`; compare-exchange families `c11_atomic_cmpxchg_*`, `atomic_cmpxchg*`; exchange/fetch families `atomic_fetch_*`, `atomic_*_fetch`, `c11_atomic_fetch_*`; legacy `__sync_*` coverage in `inc_*`, `sub_*`, `or_*`, `xor_*`, `and_*`, `nand_*`, and the large `test_op_and_fetch`.
- Dependencies/integration: validates CIR ops such as `cir.load/store atomic(...)`, `cir.atomic.cmpxchg`, `cir.atomic.xchg`, `cir.atomic.fetch`, `cir.atomic.test_and_set`, `cir.atomic.clear`, plus lowering to LLVM `load/store atomic`, `cmpxchg`, and `atomicrmw`. It also checks semantic mapping from builtin memory-order integers to IR orderings.
- Key behaviors under test: `__ATOMIC_CONSUME` maps to acquire; aggregate atomic loads collapse to integer-width loads; `__atomic_compare_exchange` writes back the old value on failure; dynamic order arguments become `switch`es; pointer atomics sometimes operate on raw integer byte values and sometimes scale by pointee size depending on builtin family; floating compare-exchange bitcasts through integer types.
- Risks: very brittle file due to massive duplication and dependence on exact op spellings, CFG shape, branch direction, and attribute ordering; target/layout assumptions are hard-coded (`align 4/8`, pointer width 64, `struct Pair` as `i64`); dynamic-order switch cases encode numeric ABI constants directly.
- Study notes: split mentally into semantic families: plain atomic load/store, cmpxchg, exchange, fetch-op, legacy `__sync_*`, and dynamic-order dispatch. The main distinction repeatedly checked is “fetch-first” vs “return new value” lowering.

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-alias.c`
Purpose: checks emission of ELF-style `alias` attributes for variables and functions, including prior extern declarations and weak aliases.

- Configuration: CIR, CIR-to-LLVM, and normal LLVM on `x86_64-unknown-linux-gnu`.
- Important symbols: `alias_var/alias_func`, `prior_decl_var/prior_decl_func`, `weak_var_alias/weak_func_alias`, and `test13_alias`.
- Dependencies/integration: exercises CIR symbol-table replacement and alias op emission (`cir.global ... alias(...)`, `cir.func ... alias(...)`), then verifies LLVM aliases match.
- Key behaviors: a prior plain `extern` must be replaced by the alias declaration rather than leaving duplicate symbols; `weak` changes alias linkage; function and variable aliases both work; aliasing with a mismatched visible type (`test13_alias`) must not assert.
- Risks: sensitive to declaration-merging behavior and linkage selection; weak alias coverage likely guards a specific branch in CIR symbol emission.
- Study notes: `test13` is the interesting negative/regression case, not a functional alias ABI test.

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-noundef.cpp`
Purpose: checks where `noundef` should and should not appear for C++ ABI-lowered parameters/returns across structs, unions, `this`, vectors, exotic pointer kinds, `nullptr_t`, and `_BitInt`.

- Configuration: C++ mode on `x86_64-gnu-linux`; compares CIR presence plus LLVM/OGCG ABI details.
- Important symbols: namespaces `check_structs`, `check_unions`, `check_this`, `check_vecs`, `check_exotic`; types `Trivial`, `NoCopy`, `Huge`, vector `i32x3`, member-pointer typedefs, and `_BitInt(3)/(127)`.
- Dependencies/integration: mostly ABI/lowering validation rather than CIR op semantics; OGCG checks are often the strongest because they show exact lowered signatures, including `sret`, `signext`, split large `_BitInt`, and `this` pointer attributes.
- Key behaviors: trivial small aggregates return/pass directly; non-trivial or large aggregates use indirect ABI paths; `this` must be `noundef nonnull align dereferenceable`; vectors are `noundef`; array/function pointers are `noundef`; member pointers and `nullptr_t` are not; small `_BitInt` gets scalar `noundef`, large `_BitInt` follows target ABI lowering.
- Risks: target-specific ABI expectations are hard-coded to x86_64 and can drift with ABI/lowering changes; CIR checks are relatively shallow compared with LLVM/OGCG checks.
- Study notes: the file is mainly a catalog of exceptions to naive “all scalars are noundef” reasoning.

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-retain.c`
Purpose: verifies `retain` attribute handling by forcing symbols into `@llvm.used`, and interaction with `used` for internal symbols via `@llvm.compiler.used`.

- Configuration: CIR and LLVM checks on `x86_64-unknown-linux-gnu`.
- Important symbols: retained globals `c0`, `g0`, `g1`, `g3`; retained functions `f0`, `f2`.
- Dependencies/integration: checks synthesis of metadata globals rather than user IR bodies.
- Key behaviors: `retain` contributes to `llvm.used`; `used, retain` on internal symbols also contributes to `llvm.compiler.used`; ordering of array members is fixed in the check.
- Risks: fragile because metadata array order is asserted exactly; semantics depend on backend retention conventions, not runtime behavior.
- Study notes: useful as a minimal map of when Clang chooses `llvm.used` vs `llvm.compiler.used`.

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-target-aarch64.c`
Purpose: validates parsing and lowering of AArch64 per-function `target(...)` attributes into CIR/LLVM `target-cpu`, `target-features`, and `tune-cpu`.

- Configuration: target triple `aarch64`; same LLVM checks used for CIR-lowered and normal LLVM output.
- Important symbols: feature/arch cases `v82`, `v82sve`, `v82sve2`, `v86sve2`; CPU/tune cases `a710`, `tunea710`, `generic`, `n1tunea710`, `svetunea710`; feature-negation cases `v1minussve`, `plusnosimd`, `minusarch`; complex combined case `all`; CPU catalog case `applem4`.
- Dependencies/integration: exercises target parser normalization, feature implication (`sve2` implies `sve`), attribute canonicalization/reuse, and CIR attribute emission.
- Key behaviors: some attribute strings should canonicalize to identical feature sets and reuse the same LLVM attribute group; `tune=` affects only `tune-cpu`; `arch=` does not imply `target-cpu`; feature negation may yield no emitted delta if it cancels defaults.
- Risks: highly version-sensitive to LLVM AArch64 feature tables and canonical ordering of `target-features`; even harmless feature list reordering can break the test.
- Study notes: read it as normalization coverage, not codegen semantics. The repeated “reuses ATTR_*” checks are about deduplication of equivalent attribute bundles.

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-target-x86.c`
Purpose: equivalent target-attribute regression suite for x86, covering CPU selection, feature enable/disable, arch levels, tune CPU, whitespace normalization, and special pseudo-features.

- Configuration: `i686-linux-gnu` with base `-target-cpu i686 -tune-cpu i686`; CIR and LLVM checked.
- Important symbols: baseline `f_default`; mixed-target examples like `f_avx_sse4_2_ivybridge`; negation cases `f_no_sse2`, `f_no_sse4`, `f_no_mmx`; arch-level cases `f_x86_64_v2/v3/v4`; tune case `f_tune_sandybridge`; special features `f_avx10_1`, `f_prefer_256_bit`, `f_no_prefer_256_bit`.
- Dependencies/integration: validates target-string parser normalization and final feature-set construction for CIR/LLVM function attrs.
- Key behaviors: `fpmath=387` is intentionally ignored; earlier declarations inherit later definition attributes (`f_use_before_def`); whitespace in target strings is normalized away; arch levels expand to full feature bundles; some negatives clear large implied feature sets.
- Risks: very brittle to target-feature database updates and canonical ordering; some checks require large explicit negative feature lists.
- Study notes: the file doubles as documentation of x86 target-string semantics and dedup behavior under CIR.

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-used.c`
Purpose: minimal regression for `__attribute__((used))` lowering.

- Configuration: CIR and LLVM on `x86_64-unknown-linux-gnu`.
- Important symbols: `g0`, `f0`, `a0`, and `pr27535`.
- Dependencies/integration: checks only construction of `@llvm.compiler.used`.
- Key behaviors: both functions and globals marked `used` appear in metadata; the `pr27535` case ensures a referenced symbol with `used` still gets preserved properly.
- Risks: order of entries is fixed in the check.
- Study notes: this is the simpler companion to `attr-retain.c`; here only `llvm.compiler.used` matters.

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-weakref.c`
Purpose: verifies that an unreferenced `weakref` declaration does not force emission of either alias or target.

- Configuration: CIR, CIR-to-LLVM, and normal LLVM on `x86_64-unknown-linux-gnu`.
- Important symbols: `weakref_target`, `weakref_alias`, `unrelated`.
- Dependencies/integration: tests dead declaration filtering during symbol emission.
- Key behaviors: `weakref_alias` and its target must be completely absent when never referenced; only `unrelated` is emitted.
- Risks: sensitive to AST-to-IR reachability rules and symbol emission policy.
- Study notes: a negative test; the `NOT` checks are the point.

## `sources/llvm-project/clang/test/CIR/CodeGen/attribute-visibility.c`
Purpose: checks translation of `visibility("hidden")` on globals and functions, alongside static/internal cases.

- Configuration: CIR, CIR-to-LLVM, and normal LLVM on `x86_64-unknown-linux-gnu`.
- Important symbols: `normal_var`, `hidden_var`, `normal_static_var`, `normal_func`, `hidden_func`.
- Dependencies/integration: validates CIR linkage/visibility flags and corresponding LLVM linkage keywords.
- Key behaviors: ordinary globals/functions are external or `dso_local`; hidden declarations get `hidden`; static storage becomes `private`/`internal`; function checks also confirm body emission.
- Risks: modest brittleness around exact CIR linkage spelling (`private`, `internal`, `dso_local`) and hidden-function formatting.
- Study notes: good small file for mapping source-level visibility attributes to CIR surface syntax.

## `sources/llvm-project/clang/test/CIR/CodeGen/base-init-eh.cpp`
Purpose: tests C++ exception-cleanup generation for base-class construction, including virtual base initialization and vtable setup.

- Configuration: C++ exceptions enabled with `-fexceptions -fcxx-exceptions` on `x86_64-unknown-linux-gnu`.
- Important symbols: `Base`, `Derived`, `VirtDerived`, `mayThrow`, `test_base_initializer`, `test_virt_base_initializer`.
- Dependencies/integration: exercises CIR EH constructs (`cir.cleanup.scope`, `cleanup eh`), base-address computation (`cir.base_class_addr`), vtable materialization, and lowering to LLVM `invoke`, `landingpad`, cleanup calls, and `resume`.
- Key behaviors: after constructing `Base`, a throwing body must destroy the already-built base; virtual inheritance additionally stores the vptr before the potentially throwing call; OGCG and CIR differ in structure but should preserve the same cleanup semantics.
- Risks: EH CFG shape is notoriously fragile; virtual table address-point offsets are ABI-sensitive; OGCG block order is already acknowledged as different from CIR-to-LLVM.
- Study notes: the central invariant is “base subobject gets cleaned up if later constructor work throws.”

## `sources/llvm-project/clang/test/CIR/CodeGen/base-to-derived.cpp`
Purpose: validates downcast address adjustment from base subobjects back to derived objects.

- Configuration: `aarch64-none-linux-android21`; CIR, CIR-to-LLVM, and OGCG compared.
- Important symbols: classes `A`, `B`, `X`; functions `castAtoX`, `castBtoX`, `castBReftoXRef`.
- Dependencies/integration: exercises `cir.derived_class_addr` and LLVM pointer arithmetic/select/branch lowering for nullable pointer casts versus non-null reference casts.
- Key behaviors: zero-offset cast from `A*` to `X*` is a no-op and needs no null check; nonzero-offset cast from `B*` to `X*` subtracts 4 bytes and must preserve null; reference cast can omit null handling because references are non-null.
- Risks: layout offset `4` is target/ABI/layout dependent; CIR assumes precise class layout knowledge from the frontend.
- Study notes: useful for understanding CIR’s distinction between nullable pointer and nonnull reference adjustments.

## `sources/llvm-project/clang/test/CIR/CodeGen/basic.c`
Purpose: broad smoke test for fundamental C CIR generation: enums, globals, locals, returns, loops, loads/stores, varargs, arithmetic, and constant folding.

- Configuration: `x86_64-unknown-linux-gnu`, `-Wno-unused-value`; CIR/LLVM/OGCG compared.
- Important symbols: enum globals `a/b/c`; functions `f1`..`f10`, `max_size`, `test_char_literal`, and global `gv`.
- Dependencies/integration: validates common CIR ops such as `cir.alloca`, `cir.load/store`, `cir.return`, `cir.for`, `cir.get_global`, arithmetic ops, constants, and argument attributes like `llvm.noundef`.
- Key behaviors: CIR keeps explicit retval slots where OGCG often returns directly; null statements and infinite empty loops still get structured CIR; global loads use `cir.get_global`; `max_size` shows constant-folded arithmetic in LLVM/OGCG but still explicit CIR arithmetic.
- Risks: some checks are style-sensitive rather than semantic, especially around alloca/retval patterns; the `CHECK` prefix is shared across enum/global checks and later fragments.
- Study notes: this file is the baseline reference for CIR textual idioms before more specialized tests.

## `sources/llvm-project/clang/test/CIR/CodeGen/basic.cpp`
Purpose: C++ counterpart to `basic.c`, focused on enums with underlying types, locals/constness, references, pointer lifetimes, and simple namespace-less ABI mangling.

- Configuration: `-std=c++20`, CIR only, with diagnostics piped through `FileCheck`.
- Important symbols: enum globals `a/b/c/d`; functions `f1`..`f5`, `max_size`, `ref_arg`, `return_ref`, `ref_local`, global `gs`.
- Dependencies/integration: exercises CIR-only emission for C++ constructs: reference parameters as pointer-like values, returning references, scoped local lifetimes via `cir.scope`, and mangled names.
- Key behaviors: enum underlying signedness differs from the C file; reference variables are stored as pointer allocas marked `const`; returning a reference returns a pointer to the referred object; `f5` deliberately models a dangling pointer escape after a scoped local.
- Risks: `f5` encodes undefined behavior in source, so the test is only about IR shape, not correctness; CIR-only checks mean there is no LLVM/OGCG cross-check here.
- Study notes: this file is useful for understanding how CIR represents C++ references explicitly as pointers plus storage metadata.
