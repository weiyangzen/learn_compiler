## `sources/bpf-next/lib/maple_tree.c`
- Purpose: core Maple Tree implementation for range-indexed storage in the kernel, including lookup, iteration, insertion, overwrite, erase, allocation-gap search, duplication, destruction, and debug validation/dump support.
- Important symbols/configuration: `ma_state` drives cursor/status (`ma_start`, `ma_active`, `ma_none`, `ma_root`, `ma_pause`, overflow/underflow/error); node typing is encoded in low bits via `mte_node_type()`, `mt_mk_node()`, `mte_mk_root()`; slot/pivot shape is table-driven by `mt_slots[]`, `mt_pivots[]`, `mt_min_slots[]`; `CONFIG_DEBUG_MAPLE_TREE` and `CONFIG_DEBUG_VM_MAPLE_TREE` enable stronger validation and unhashed pointer dumps.
- Dependencies: uses RCU (`rcu_dereference_*`, `call_rcu`, `kfree_rcu`), slab cache allocation (`maple_node_cache`, sheaf helpers), xarray internal-entry tagging (`xa_is_node`, `xa_is_internal`, `xa_is_zero`), lockdep/write-lock predicates, and tracepoints from `trace/events/maple_tree.h`.
- Integration role: this is the backing implementation behind exported Maple Tree APIs such as `mas_walk`, `mas_store`, `mas_store_gfp`, `mas_insert`, `mas_erase`, `mas_next/prev/find`, `mas_empty_area*`, `mtree_load/store/insert/erase`, `mtree_alloc_*`, `mtree_dup`, and tree teardown.
- Write-path structure: writes classify into `store_type` cases (`wr_exact_fit`, append, slot update, node rewrite, spanning store, split, rebalance, new/store root); preallocation is calculated up front (`mas_prealloc_calc`, `mas_wr_preallocate`) to support lock-safe retries and RCU-safe node replacement.
- Data-structure mechanics: pivots encode inclusive range ends; dense nodes imply pivots by index, range/arange nodes store pivots explicitly; allocation trees additionally maintain per-slot gap metadata and propagate max-gap updates upward.
- Lifetime/concurrency: dead nodes are self-parented (`mte_set_node_dead`) and guarded with memory barriers; readers must tolerate retries on dead nodes; full subtree replacement uses “topiary” cleanup lists plus deferred RCU free walking.
- Risks/study notes: very high complexity around parent-pointer bit packing, NULL-as-gap semantics, spanning writes, and metadata maintenance; correctness depends on subtle ordering and retry behavior. Best study path is `mas_start`/`mtree_range_walk` for reads, `mas_wr_store_type` + `mas_wr_store_entry` for writes, then duplication/destruction and `mt_validate` for invariants.

## `sources/bpf-next/lib/math/Kconfig`
- Purpose: Kconfig entries for optional math helper libraries and test-facing components under `lib/math`.
- Important symbols/configuration: user-visible tristates are `CORDIC` and `PRIME_NUMBERS`; `POLYNOMIAL` and `RATIONAL` are tristates without prompts, so they are intended to be selected by other config entries rather than directly by users.
- Integration role: controls whether corresponding objects in `lib/math/Makefile` are built as built-ins or modules.
- Risks/study notes: unprompted tristates mean feature reachability depends on other Kconfig select/depends chains not shown here.

## `sources/bpf-next/lib/math/Makefile`
- Purpose: build manifest for the math helper library directory.
- Important symbols/configuration: unconditional core objects are `div64.o`, `gcd.o`, `lcm.o`, `int_log.o`, `int_pow.o`, `int_sqrt.o`, `reciprocal_div.o`; optional objects map to `CONFIG_CORDIC`, `CONFIG_POLYNOMIAL`, `CONFIG_PRIME_NUMBERS`, `CONFIG_RATIONAL`.
- Integration role: also wires in dedicated test modules (`test_div64.o`, `test_mul_u64_u64_div_u64.o`) and descends into `tests/` for KUnit coverage.
- Risks/study notes: the directory mixes production helpers, loadable self-tests, and KUnit tests; ABI/export consumers may depend on whether helpers are built-in versus modular.

## `sources/bpf-next/lib/math/cordic.c`
- Purpose: fixed-point CORDIC implementation to compute I/Q coordinates for an input angle.
- Important symbols/configuration: `arctan_table[]` stores precomputed rotation steps; exported API is `cordic_calc_iq(s32 theta)` returning `struct cordic_iq`; uses `CORDIC_FIXED`, `CORDIC_FLOAT`, `CORDIC_NUM_ITER`, and `CORDIC_ANGLE_GEN` from `<linux/cordic.h>`.
- Dependencies: Linux module/export framework plus fixed-point constants/macros from the public header.
- Integration role: reusable math helper for consumers that need trig-like rotation without floating point.
- Risks/study notes: angle normalization around `[-180, 180]` and quadrant folding are easy to get wrong when auditing behavior; output precision is bounded by the hardcoded iteration count and lookup table length.

## `sources/bpf-next/lib/math/div64.c`
- Purpose: generic kernel division/multiply-divide helpers, especially for 32-bit architectures lacking efficient native 64-bit division.
- Important symbols/configuration: conditional implementations for `__div64_32`, `div_s64_rem`, `div64_u64_rem`, `div64_u64`, `div64_s64`, `iter_div_u64_rem`, and `mul_u64_add_u64_div_u64`; large parts are guarded by `BITS_PER_LONG == 32`, weak-symbol overrides, and macro redefinition hooks.
- Dependencies: bit/log helpers (`fls`, `__builtin_clzll`), `do_div`, math64 interfaces, and optional native `__int128`.
- Integration role: central arithmetic backend used widely by kernel code and re-included by the test module to validate generic fallback paths.
- Risks/study notes: many interfaces are designed to be overridden by architecture code or by local macro renaming; the long-division path in `mul_u64_add_u64_div_u64()` has overflow/saturation behavior that callers must understand.

## `sources/bpf-next/lib/math/gcd.c`
- Purpose: greatest-common-divisor helper for `unsigned long`.
- Important symbols/configuration: exported `gcd()` chooses between a binary GCD implementation and an alternate even/odd normalization path; `DEFINE_STATIC_KEY_TRUE(efficient_ffs_key)` plus `CONFIG_CPU_NO_EFFICIENT_FFS` gate the fast `__ffs`-based algorithm.
- Dependencies: static branches, bit operations, and `swap()`.
- Integration role: base arithmetic primitive used directly and by `lcm.c`.
- Risks/study notes: runtime behavior depends on static-branch state and architecture config; edge handling for zero inputs is explicit and worth noting for callers.

## `sources/bpf-next/lib/math/int_log.c`
- Purpose: fixed-point base-2 and base-10 logarithms for `u32` values.
- Important symbols/configuration: `logtable[256]` plus interpolation drive `intlog2()`, which returns `log2(value) * 2^24`; `intlog10()` derives from `intlog2()` using a fixed multiplier constant.
- Dependencies: `fls`, warnings via `WARN_ON`, and kernel types/export support.
- Integration role: lightweight integer log helper for code that cannot use floating point.
- Risks/study notes: `value == 0` is treated as invalid and returns `0` after warning; tests explicitly accept approximation error, so callers should treat outputs as fixed-point approximations, not exact logs.

## `sources/bpf-next/lib/math/int_pow.c`
- Purpose: integer exponentiation helper using exponentiation by squaring.
- Important symbols/configuration: exported `u64 int_pow(u64 base, unsigned int exp)`.
- Dependencies: only basic integer types and export support.
- Integration role: reusable math primitive with minimal overhead.
- Risks/study notes: no overflow detection; semantics are plain modulo-`u64` multiplication.

## `sources/bpf-next/lib/math/int_sqrt.c`
- Purpose: integer square-root helpers returning `floor(sqrt(x))`.
- Important symbols/configuration: `int_sqrt(unsigned long)` implements shift-and-subtract; `int_sqrt64(u64)` exists only on platforms with `BITS_PER_LONG < 64`.
- Dependencies: `__fls`, `fls64`, limits, export support.
- Integration role: shared integer-root primitive; also used by prime testing code.
- Risks/study notes: architecture width changes which API is compiled; 32-bit builds rely on the separate `int_sqrt64()` path for true 64-bit inputs.

## `sources/bpf-next/lib/math/lcm.c`
- Purpose: lowest-common-multiple helpers.
- Important symbols/configuration: `lcm()` uses `(a / gcd(a, b)) * b`; `lcm_not_zero()` falls back to the non-zero operand if the normal LCM result is zero.
- Dependencies: `gcd()` and export support.
- Integration role: thin arithmetic convenience wrapper on top of GCD.
- Risks/study notes: no overflow protection in the multiplication step; `lcm_not_zero()` intentionally changes zero-result behavior and is not a pure mathematical LCM.

## `sources/bpf-next/lib/math/polynomial.c`
- Purpose: generic integer-only polynomial evaluation using redistributed coefficients/dividers.
- Important symbols/configuration: exported `polynomial_calc(const struct polynomial *poly, long data)` walks `struct polynomial_term` entries until a degree-0 term is processed; `total_divider` defaults to `1` when zero.
- Dependencies: `mult_frac()` and public polynomial descriptors from `<linux/polynomial.h>`.
- Integration role: supports drivers or subsystems that need calibrated polynomial transforms without floating-point math.
- Risks/study notes: correctness depends heavily on caller-supplied coefficient scaling (“factor redistribution”); loop termination assumes the term list ends at a constant term.

## `sources/bpf-next/lib/math/prime_numbers.c`
- Purpose: prime-number cache and query library with optional KUnit-only visibility helpers.
- Important symbols/configuration: bootstraps from architecture-sized `small_primes`; global RCU-protected `primes` cache expands via `expand_to_next_prime()` using a Sieve of Eratosthenes bitmap; exported APIs are `next_prime_number()` and `is_prime_number()`.
- Dependencies: RCU, mutex, bitmaps, slab allocation, `int_sqrt()`, and private struct definition from `prime_numbers_private.h`.
- Integration role: shared numeric helper, with test mode exposing `with_primes()` and `slow_is_prime_number()` when `CONFIG_PRIME_NUMBERS_KUNIT_TEST` is enabled.
- Risks/study notes: expansion can fail and silently degrade to slow trial division; cache growth is monotonic until module exit cleanup; `ULONG_MAX` is used as the terminal sentinel in the slow path.

## `sources/bpf-next/lib/math/prime_numbers_private.h`
- Purpose: private shared definitions for the prime-number implementation and its tests.
- Important symbols/configuration: `struct primes` contains RCU header, `last`, `sz`, and a flexible-array bitmap; under `CONFIG_PRIME_NUMBERS_KUNIT_TEST`, exposes `primes_fn`, `with_primes()`, and `slow_is_prime_number()`.
- Integration role: internal contract between `prime_numbers.c` and `prime_numbers_kunit.c`.
- Risks/study notes: this header is intentionally not a public API; test-only declarations are config-gated.

## `sources/bpf-next/lib/math/rational.c`
- Purpose: best rational approximation under numerator/denominator bounds using continued fractions.
- Important symbols/configuration: exported `rational_best_approximation()` maintains convergents/semi-convergents and clamps to `max_numerator`/`max_denominator`.
- Dependencies: kernel `min()`, limits, export/module support.
- Integration role: helper for hardware configuration problems that need bounded register-friendly fractional approximations.
- Risks/study notes: the tie-break logic when bounds are exceeded is subtle; this is approximation logic, not exact fraction reduction.

## `sources/bpf-next/lib/math/reciprocal_div.c`
- Purpose: precompute reciprocal-multiply parameters for replacing divisions by a constant divisor.
- Important symbols/configuration: exported `reciprocal_value(u32 d)` returns legacy `struct reciprocal_value`; `reciprocal_value_adv(u32 d, u8 prec)` returns richer `struct reciprocal_value_adv` including `is_wide_m`.
- Dependencies: `fls`, `do_div`, warnings, min/max helpers, public reciprocal-div header.
- Integration role: setup side of fast reciprocal-division call sites elsewhere in the kernel.
- Risks/study notes: `reciprocal_value_adv()` explicitly warns when `ceil(log2(d)) == 32`; callers must avoid unsupported divisors described in the public header.

## `sources/bpf-next/lib/math/test_div64.c`
- Purpose: module-based self-test for 64-bit dividend / 32-bit divisor `do_div()` behavior.
- Important symbols/configuration: exhaustive static tables of dividends, divisors, and expected quotient/remainder pairs; `test_div64_one` macro forces both constant-divisor and variable-divisor paths.
- Dependencies: module init/exit, `ktime_get_ts64`, `timespec64_sub`, and `<asm/div64.h>`.
- Integration role: validates arithmetic correctness across compiler/codegen paths rather than exposing runtime functionality.
- Risks/study notes: this is a loadable test module, not KUnit; result coverage is deterministic but table-maintenance-heavy.

## `sources/bpf-next/lib/math/test_mul_u64_u64_div_u64.c`
- Purpose: module-based verification of `mul_u64_u64_div_u64()` and roundup variants, including the generic fallback implementation.
- Important symbols/configuration: `test_values[]` stores expected exact and roundup results; `test_run()` exercises the normal exported helper, a locally recompiled generic implementation, and on 64-bit hosts a forced 32-bit-iteration variant.
- Dependencies: includes `div64.c` twice with macro renaming to build private test copies; uses ktime for timing and kernel module infrastructure.
- Integration role: regression test for tricky multiply-divide arithmetic and for fallback code paths that may not be used natively on the current architecture.
- Risks/study notes: macro-based self-inclusion is deliberate and important here; reading this file helps understand which symbols in `div64.c` are override/customization points.

## `sources/bpf-next/lib/math/tests/Makefile`
- Purpose: KUnit build manifest for math-library tests.
- Important symbols/configuration: each test object is gated by its own `CONFIG_*_KUNIT_TEST` symbol.
- Integration role: separates KUnit coverage from the standalone module self-tests in the parent directory.
- Risks/study notes: only helpers with listed configs get KUnit coverage in this subset.

## `sources/bpf-next/lib/math/tests/gcd_kunit.c`
- Purpose: parameterized KUnit suite for `gcd()`.
- Important symbols/configuration: `params[]` covers normal inputs, zero cases, equal values, and `ULONG_MAX`; uses `KUNIT_ARRAY_PARAM` and `KUNIT_CASE_PARAM`.
- Dependencies: KUnit plus `<linux/gcd.h>`.
- Integration role: basic correctness coverage for the exported GCD helper.
- Risks/study notes: tests functional results only, not the static-branch algorithm selection.

## `sources/bpf-next/lib/math/tests/int_log_kunit.c`
- Purpose: KUnit coverage for `intlog2()` and `intlog10()`.
- Important symbols/configuration: separate parameter tables include `0` and document that expected values include approximation error.
- Dependencies: KUnit and `<linux/int_log.h>`.
- Integration role: locks in current fixed-point outputs, including warning-triggering zero-input behavior returning `0`.
- Risks/study notes: these tests validate numerical output constants, so table changes or interpolation tweaks will require synchronized expectation updates.

## `sources/bpf-next/lib/math/tests/int_pow_kunit.c`
- Purpose: parameterized KUnit tests for `int_pow()`.
- Important symbols/configuration: cases cover exponent zero/one, zero/one bases, ordinary powers, and large results up to `2^63`.
- Dependencies: KUnit and `<linux/math.h>`.
- Integration role: straightforward regression coverage for exponentiation-by-squaring behavior.
- Risks/study notes: no overflow assertions beyond chosen examples.

## `sources/bpf-next/lib/math/tests/int_sqrt_kunit.c`
- Purpose: KUnit validation for `int_sqrt()`.
- Important symbols/configuration: parameter table spans small values, near-perfect squares, and large values up to `ULONG_MAX`-relevant cases.
- Dependencies: KUnit, math/limits headers.
- Integration role: checks floor-root semantics over representative boundary cases.
- Risks/study notes: expected results are width-sensitive in spirit, but the file hardcodes a `ULONG_MAX for 32-bit` case value; portability interpretation depends on test configuration.

## `sources/bpf-next/lib/math/tests/prime_numbers_kunit.c`
- Purpose: KUnit coverage for prime cache behavior by comparing fast and slow primality checks and verifying `next_prime_number()` sequencing.
- Important symbols/configuration: `prime_numbers_test()` iterates up to `65536`; `suite_exit` dumps cache state through test-only `with_primes()`.
- Dependencies: KUnit, public prime API, and the private test header.
- Integration role: validates cache-backed results against the slow reference implementation exposed only in KUnit builds.
- Risks/study notes: test inspects internal cache shape only at suite exit; it does not directly force memory-allocation failure fallback paths.

## `sources/bpf-next/lib/math/tests/rational_kunit.c`
- Purpose: KUnit tests for `rational_best_approximation()`.
- Important symbols/configuration: parameter set targets exact answers, convergents, semi-convergents, and numerator/denominator bound pressure.
- Dependencies: KUnit and `<linux/rational.h>`.
- Integration role: regression coverage for the continued-fraction decision logic.
- Risks/study notes: this is valuable for understanding the overflow/bounds branch in `rational.c`, because expected outcomes distinguish previous convergent vs semi-convergent selection.

## `sources/bpf-next/lib/memcat_p.c`
- Purpose: concatenate two NULL-terminated pointer arrays into a newly allocated NULL-terminated array.
- Important symbols/configuration: exported `__memcat_p(void **a, void **b)` counts both arrays, allocates `nr` entries with `kmalloc_array()`, then back-fills from the end.
- Dependencies: slab allocation.
- Integration role: generic utility for pointer-vector composition elsewhere in the kernel.
- Risks/study notes: assumes both inputs are valid NULL-terminated arrays; reverse-copy loop is compact but non-obvious on first read.

## `sources/bpf-next/lib/memory-notifier-error-inject.c`
- Purpose: loadable error-injection module for memory hotplug notifier chains.
- Important symbols/configuration: configurable `priority` module parameter; `memory_notifier_err_inject.actions` exposes injection points for `MEM_GOING_ONLINE` and `MEM_GOING_OFFLINE`.
- Dependencies: generic notifier error-injection support from local `"notifier-error-inject.h"`, debugfs, and memory notifier registration APIs.
- Integration role: test/debug tooling to force notifier failures and validate memory-hotplug error handling.
- Risks/study notes: cleanup path removes debugfs on registration failure; visible action surface is limited to the events listed here.

## `sources/bpf-next/lib/memregion.c`
- Purpose: allocate/free integer IDs representing differentiated memory regions.
- Important symbols/configuration: static global `DEFINE_IDA(memregion_ids)`; exported `memregion_alloc()` and `memregion_free()`.
- Dependencies: IDA allocator.
- Integration role: tiny wrapper module that centralizes ID namespace management for memory-region identifiers.
- Risks/study notes: no additional policy or validation beyond IDA behavior.

## `sources/bpf-next/lib/memweight.c`
- Purpose: count set bits across an arbitrary memory region.
- Important symbols/configuration: exported `memweight(const void *ptr, size_t bytes)` handles unaligned leading bytes, aligned bulk via `bitmap_weight()`, and trailing bytes.
- Dependencies: `hweight8`, `bitmap_weight`, `BUG_ON`.
- Integration role: byte-buffer bitcount helper, more general than word-aligned bitmap-only helpers.
- Risks/study notes: explicit final-byte loop exists to preserve correctness on big-endian systems; large bulk sizes trip a defensive `BUG_ON`.

## `sources/bpf-next/lib/min_heap.c`
- Purpose: exported out-of-line wrappers for inline min-heap helpers.
- Important symbols/configuration: symbols such as `__min_heap_init`, `__min_heap_peek`, `__min_heap_push/pop/del`, and sift/heapify wrappers all forward to `*_inline` implementations.
- Dependencies: public `<linux/min_heap.h>` definitions and callback struct.
- Integration role: provides linkable exported symbols for heap operations whose logic primarily lives in header inlines.
- Risks/study notes: behavior is defined by the inline/header implementation, not here; this file is mostly ABI/export glue.

## `sources/bpf-next/lib/muldi3.c`
- Purpose: compiler-runtime style signed 64-bit multiplication helper `__muldi3`.
- Important symbols/configuration: builds partial products with `umul_ppmm`/`__umulsidi3` if not already supplied; uses `DWunion` from `<linux/libgcc.h>`.
- Dependencies: libgcc-style support types/macros and export support.
- Integration role: fallback arithmetic runtime support for toolchains/architectures needing an explicit `__muldi3`.
- Risks/study notes: heavily macro-driven and intended to interoperate with architecture overrides; notrace/export status suggests low-level runtime usage.

## `sources/bpf-next/lib/net_utils.c`
- Purpose: parse colon-delimited Ethernet MAC strings into binary form.
- Important symbols/configuration: exported `mac_pton(const char *s, u8 *mac)` requires `MAC_ADDR_STR_LEN`, validates hex digits and separators, and only writes output after full validation.
- Dependencies: string helpers, ctype, `hex_to_bin`, Ethernet constants.
- Integration role: small shared parser utility for network-facing code.
- Risks/study notes: expects exact canonical `xx:xx:xx:xx:xx:xx` formatting; rejects shorter strings early via `strnlen`.

## `sources/bpf-next/lib/netdev-notifier-error-inject.c`
- Purpose: loadable error-injection module for netdevice notifier chains.
- Important symbols/configuration: `priority` module parameter; `netdev_notifier_err_inject.actions` includes registration, MTU/name changes, pre-up, type change, post-init, and upper-device change hooks.
- Dependencies: shared notifier error-injection support, debugfs, and netdevice notifier registration APIs.
- Integration role: test/debug mechanism for forcing failures in selected netdevice notifier events.
- Risks/study notes: supported injection points are explicitly enumerated; like the memory variant, cleanup is simple and tied to notifier registration lifecycle.
