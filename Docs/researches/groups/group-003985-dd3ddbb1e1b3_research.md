## `sources/bpf-next/lib/test_xarray.c`
- Purpose: standalone kernel module selftest for the XArray core and advanced `xas_*` API, not a KUnit suite. `module_init(xarray_checks)` runs a very large battery and prints `tests_passed/tests_run`.
- Important symbols/config: `XA_BUG_ON` is locally redefined when `XA_DEBUG` is off so failures increment counters and dump state instead of hard-stopping immediately. `order_limit` and many branches depend on `CONFIG_XARRAY_MULTI`; allocation behavior also exercises `XA_FLAGS_ALLOC`.
- Dependencies: heavy use of `<linux/xarray.h>` internals plus locking/RCU (`xas_lock*`, `rcu_read_lock`, `XA_STATE[_ORDER]`), node helpers like `xa_head()`, `xa_to_node()`, `xa_delete_node()`, and scheduling via `schedule()`.
- Integration role: regression coverage for almost every visible XArray behavior here: load/store, marks, retries, shrink, reserve/release, cmpxchg, multi-order entries, alloc/cyclic alloc, find/iteration, movement APIs, range creation, splitting, workingset shadow nodes, and destroy semantics.
- Risks: this file reaches into implementation details, so internal refactors can break tests even if public behavior is unchanged; several paths are highly config-sensitive; some loops are intentionally huge (`check_multi_store_advanced()` comments “About 117 million tests”); correctness also depends on lock/RCU discipline.
- Study notes: the helper layering is useful to read first: `xa_mk_index()`, `xa_store_order()`, `xa_alloc_index()`, then the grouped `check_*` functions. The “advanced” multi-store helpers explicitly mimic page-cache call patterns, so they document expected XArray usage beyond toy tests.

## `sources/bpf-next/lib/tests/Makefile`
- Purpose: build manifest for `lib/tests` KUnit and library selftest objects.
- Important symbols/config: every object is gated by `obj-$(CONFIG_...)`; per-object flags disable specific warnings or plugins, e.g. `CFLAGS_fortify_kunit.o`, `CFLAGS_printf_kunit.o`, `CFLAGS_test_fprobe.o`.
- Dependencies: standard kernel kbuild conventions; `module/` is included only with `CONFIG_TEST_RUNTIME_MODULE`.
- Integration role: this is the registration point that makes each test file part of the kernel build when its config is enabled.
- Risks: build behavior is partly encoded in per-target flags, so compiler-version quirks are being worked around here; missing or wrong `CONFIG_*` settings silently exclude tests.
- Study notes: `test_xarray.c` is outside this directory and not listed here, so its build plumbing lives elsewhere.

## `sources/bpf-next/lib/tests/base64_kunit.c`
- Purpose: KUnit coverage for `base64_encode()`/`base64_decode()` including correctness, variant handling, and lightweight benchmarking.
- Important symbols/config: helpers `expect_encode_ok()`, `expect_decode_ok()`, `expect_decode_err()` centralize assertions; `base64_performance_tests()` logs per-run nanoseconds using `ktime_get_ns()` and `kunit_info()`. Variants exercised are `BASE64_STD`, `BASE64_URLSAFE`, and `BASE64_IMAP`.
- Dependencies: `<linux/base64.h>`, KUnit, heap allocation (`kmalloc/kfree`), and random input generation via `get_random_bytes()`.
- Integration role: validates canonical RFC-style examples, padding/no-padding behavior, invalid input rejection, and variant-specific alphabet substitutions.
- Risks: the performance test is informational, not stable benchmarking; fixed-size stack buffers in helper tests assume small vectors; error contract is hard-coded as `-1`.
- Study notes: the variant test is the clearest quick read because it shows exactly how STD output is transformed into URL-safe and IMAP alphabets before round-tripping through decode.

## `sources/bpf-next/lib/tests/bitfield_kunit.c`
- Purpose: KUnit tests for `linux/bitfield.h` encode/get helpers across native, little-endian, and big-endian wrappers.
- Important symbols/config: macro families `CHECK_ENC_GET_U/LE/BE` and `CHECK()` drive most assertions. `test_bitfields_constants()` is intended to optimize away entirely; `TEST_BITFIELD_COMPILE` optionally enables negative compile-time cases.
- Dependencies: `<linux/bitfield.h>`, endian conversion helpers, KUnit.
- Integration role: checks that `*_encode_bits()` and `*_get_bits()` agree across widths (`8/16/32/64`) and storage endianness.
- Risks: coverage is mostly macro/compile-time semantics, so it will not expose runtime-only issues; optional compile-fail checks are disabled unless `TEST_BITFIELD_COMPILE` is defined.
- Study notes: this file is best read as a specification for helper families rather than as algorithmic code.

## `sources/bpf-next/lib/tests/bitops_kunit.c`
- Purpose: parameterized KUnit tests for common bitmap bit operations and `get_count_order*()` helpers.
- Important symbols/config: `KUNIT_ARRAY_PARAM_DESC(bitops, ...)` and `KUNIT_ARRAY_PARAM_DESC(order, ...)` generate parameter sets; `CONFIG_64BIT` adds `test_get_count_order_long()`.
- Dependencies: `<linux/bitops.h>`, bitmap helpers like `DECLARE_BITMAP`, `bitmap_zero`, `find_first_bit`, and KUnit.
- Integration role: verifies basic set/clear/change/test-and-* semantics on selected bit numbers and validates count-to-order rounding rules.
- Risks: exercises only single-threaded semantics and a handful of bit positions; it does not probe atomicity or memory-order guarantees of the bitops API.
- Study notes: the file is narrowly scoped and easy to map one test function to one public helper family.

## `sources/bpf-next/lib/tests/blackhole_dev_kunit.c`
- Purpose: smoke test for the network stack’s `blackhole_netdev` by constructing an IPv6/UDP skb and transmitting it.
- Important symbols/config: `SKB_SIZE`, `HEAD_SIZE`, `TAIL_SIZE`, `UDP_PORT`; test entry is `test_blackholedev()`.
- Dependencies: skb/netdevice headers, IPv6/UDP structures, `alloc_skb()`, `skb_push()`, `skb_set_*_header()`, and `dev_queue_xmit()`.
- Integration role: regression guard against crashes when the stack handles packets whose `skb->dev` is the blackhole device.
- Risks: success criterion is only `NET_XMIT_SUCCESS` plus “no crash”; packet contents are synthetic and minimal; behavior depends on global `blackhole_netdev` availability from net subsystem init.
- Study notes: useful as an example of hand-building a kernel skb with transport/network/mac headers in reverse order.

## `sources/bpf-next/lib/tests/checksum_kunit.c`
- Purpose: KUnit verification for checksum primitives: `csum_partial`, `csum_fold`, `ip_fast_csum`, and `csum_ipv6_magic`.
- Important symbols/config: large precomputed tables (`expected_results`, `init_sums_no_overflow`, `expected_csum_ipv6_magic`, `expected_fast_csum`) are the oracle. Helpers `to_sum16()` and `to_wsum()` normalize endian handling.
- Dependencies: `<asm/checksum.h>`, `<net/ip6_checksum.h>`, KUnit, and `CONFIG_NET` for the IPv6 magic test.
- Integration role: stresses checksum logic across many lengths, alignments, all-carry/no-carry scenarios, IPv4 header words, and IPv6 pseudo-header inputs.
- Risks: table-driven expectations are architecture-endian sensitive by design; if the tables are wrong, the tests become misleading; large constant blobs make maintenance harder.
- Study notes: `assert_setup_correct()` is the sanity anchor; the three `test_csum_*inputs()` cases clearly separate randomized regression data from carry-behavior reasoning.

## `sources/bpf-next/lib/tests/cmdline_kunit.c`
- Purpose: KUnit tests for command-line parsing helpers from `cmdline.c`, mainly `get_option()` and `get_options()`.
- Important symbols/config: malformed token tables `cmdline_test_strings`/`cmdline_test_values` and range-expansion tables `cmdline_test_range_strings`/`cmdline_test_range_values` fully drive expected behavior.
- Dependencies: KUnit, kernel string/random helpers, and the parsing APIs from core kernel headers.
- Integration role: validates pointer advancement, integer presence/absence handling, and range list expansion/validation behavior.
- Risks: some tests inject random numeric prefixes/suffixes via `get_random_u8()`, so the exact string changes per run even though the expected parse shape does not; malformed-input handling is hard-coded to current parser semantics.
- Study notes: `cmdline_do_one_test()` and `cmdline_do_one_range_test()` are the only real logic; the rest is input matrix coverage.

## `sources/bpf-next/lib/tests/cpumask_kunit.c`
- Purpose: KUnit coverage for cpumask query and iteration helpers.
- Important symbols/config: assertion macros compare iterator traversal counts to `cpumask_weight()` results. `test_cpumask_init()` seeds `mask_empty` and `mask_all`. Built-in dynamic masks are checked with `cpu_hotplug_disable()/enable()`.
- Dependencies: `<linux/cpu.h>`, `<linux/cpumask.h>`, KUnit, and runtime topology globals like `nr_cpu_ids`.
- Integration role: checks weight, first/last/next helpers, generic iterators, wrapped iterators, and built-in masks (`possible`, `online`, `present`).
- Risks: expectations are topology-dependent, so the suite assumes stable CPU-hotplug state while running; it verifies iterator cardinality, not ordering beyond what helper APIs imply.
- Study notes: the macros are the main value here; they encode how kernel developers expect `for_each_cpu*` iteration to relate to mask operations.

## `sources/bpf-next/lib/tests/ffs_kunit.c`
- Purpose: broad KUnit regression suite for bit-scan helpers: `ffs`, `fls`, `__ffs`, `__fls`, `fls64`, `__ffs64`, and `ffz`.
- Important symbols/config: table-driven cases for 32-bit and 64-bit patterns plus relationship validators that assert invariants like `ffs(x) == __ffs(x) + 1` for nonzero inputs. `CREATE_WRAPPER()` builds compile-time tests for `__attribute_const__`.
- Dependencies: `<linux/bitops.h>`, KUnit, `BUILD_BUG_ON`, and barrier helpers.
- Integration role: checks exact outputs on edge patterns, cross-validates related APIs mathematically, and guards optimization attributes that affect compile-time constant folding.
- Risks: zero-input behavior for `__ffs/__fls/__ffs64` is intentionally skipped because it is undefined; some expectations around plain-width constants are architecture-width sensitive but the file keeps those checks explicit.
- Study notes: this is half functional suite, half compiler-contract suite; the attribute-const test is there to catch optimizer regressions, not runtime bit math bugs.

## `sources/bpf-next/lib/tests/fortify_kunit.c`
- Purpose: runtime KUnit harness for `CONFIG_FORTIFY_SOURCE`, including string/memory API overflow detection and object-size builtin behavior.
- Important symbols/config: the file redefines `fortify_panic()` and `fortify_warn_once()` before including string headers so overflows increment counters instead of only warning. Resources `fortify_read_overflows` and `fortify_write_overflows` track per-test events.
- Dependencies: KUnit core/device APIs, string/alloc/vmalloc/devm allocators, compiler builtins like `__builtin_object_size` and optionally `__builtin_dynamic_object_size`, plus `CONFIG_FORTIFY_SOURCE`.
- Integration role: validates compile-time and runtime fortify coverage over allocators, `strlen`/`str*` APIs, `mem*` APIs, and object-size propagation through allocator annotations.
- Risks: highly compiler-dependent; many expectations differ when dynamic object size support is absent; behavior also changes under `DEBUG` because reporting macros become noisy. The test intentionally overrides fortify internals, so include order matters.
- Study notes: the allocator/object-size macros (`check_const`, `check_dynamic`, `DEFINE_ALLOC_SIZE_TEST_PAIR`) are the core scaffolding. This file doubles as documentation for what FORTIFY is expected to catch and what safe truncation should still allow.

## `sources/bpf-next/lib/tests/glob_kunit.c`
- Purpose: parameterized KUnit tests for `glob_match()`.
- Important symbols/config: `glob_test_case` covers literals, empty strings, character classes, negated classes, range syntax corner cases, `?`, `*`, and multi-asterisk backtracking. `KUNIT_ARRAY_PARAM(glob, ...)` generates readable case descriptions.
- Dependencies: `<linux/glob.h>`, KUnit.
- Integration role: acts as a compact behavioral spec for the kernel glob matcher’s accepted pattern syntax and matching semantics.
- Risks: coverage is ASCII-centric and focused on parser/matcher logic, not performance or pathological backtracking cost.
- Study notes: the “corner cases in character class parsing” block is the highest-value part if you need the matcher’s exact grammar.

## `sources/bpf-next/lib/tests/hashtable_test.c`
- Purpose: KUnit tests for the kernel hashtable macros and iterator variants.
- Important symbols/config: stack-local `DEFINE_HASHTABLE()`/`DECLARE_HASHTABLE()` instances and `struct hashtable_test_entry` with `visited` counters let the tests verify traversal.
- Dependencies: `<linux/hashtable.h>`, KUnit, hlist nodes.
- Integration role: checks initialization, emptiness, node hashed state, add/delete behavior, full-table iteration, safe iteration with deletion, and `hash_for_each_possible*()` semantics.
- Risks: bucket-collision behavior is handled conditionally by recording bucket indices, so some expectations depend on hash placement; tests do not cover resizing or concurrent use.
- Study notes: this file is mostly a macro-usage cookbook for the public hashtable API.

## `sources/bpf-next/lib/tests/is_signed_type_kunit.c`
- Purpose: KUnit smoke test for the `is_signed_type()` compiler/helper trait.
- Important symbols/config: uses two enums (`unsigned_enum`, `signed_enum`) to check enum handling in addition to primitive integers, pointers, and `bool`.
- Dependencies: `<linux/compiler.h>`, KUnit.
- Integration role: guards the helper’s compile-time classification of common type categories.
- Risks: plain `char` and enum signedness semantics are subtle and helper-specific, so these expectations are tightly bound to current kernel/compiler conventions.
- Study notes: tiny file, but useful if you need examples of how the kernel expects `is_signed_type()` to classify non-integer scalar types.

## `sources/bpf-next/lib/tests/kfifo_kunit.c`
- Purpose: KUnit coverage for the generic `kfifo` API.
- Important symbols/config: tests static `DEFINE_KFIFO`, `DECLARE_KFIFO` + `INIT_KFIFO`, and pointer FIFOs via `DECLARE_KFIFO_PTR` + `kfifo_alloc/free`. Core helpers exercised are `kfifo_put/get/in/out/peek/reset/len/is_empty`.
- Dependencies: `<linux/kfifo.h>`, KUnit, heap allocation for pointer FIFO backing storage.
- Integration role: validates initialization, element counts, single-element and bulk enqueue/dequeue, peek semantics, and equivalence of declaration styles.
- Risks: does not probe wrap-around edge cases near full capacity, overflow/full return behavior, or concurrent producer/consumer usage.
- Study notes: this is straightforward API-orientation material; the pointer FIFO test is the only one that exercises dynamic backing allocation.

## `sources/bpf-next/lib/tests/kunit_iov_iter.c`
- Purpose: deep KUnit regression suite for kernel-backed `iov_iter` variants and related extraction helpers.
- Important symbols/config: reusable scaffolding creates patterned 1 MiB buffers/pages and loads iterators for `KVEC`, `BVEC`, `FOLIOQ`, `XARRAY`, and `UBUF`. Major operations tested are `copy_to_iter`, `copy_from_iter`, `iov_iter_extract_pages`, and `extract_iter_to_sg`.
- Dependencies: VM/page allocators, `vmap/vfree`, `alloc_pages_bulk`, `iov_iter_*` constructors, `folio_queue`, `xarray`, scatterlists, user mappings via `kunit_vm_mmap`, and page pin/unpin logic.
- Integration role: validates that each iterator backend preserves ordering, offsets, lengths, and page extraction semantics consistently across copy and SG-conversion paths.
- Risks: complex memory setup means failures may come from MM/page assumptions rather than iterator logic; page merging in BVEC mode and user-page pinning make behavior backend-sensitive; coverage is broad but only for kernel-backed iterator types explicitly constructed here.
- Study notes: the file follows a strong pattern: build buffer with `pattern()`, load iterator, exercise operation, reconstruct expected bytes, compare. The per-backend loader helpers (`iov_kunit_load_*`) are the right entry point when reading.

## `sources/bpf-next/lib/tests/list-private-test.c`
- Purpose: compilation/smoke test for private list primitives rather than a semantic data-structure test.
- Important symbols/config: `__private` is redefined to `volatile` and `ACCESS_PRIVATE` is redefined to force explicit access conversion, so misuse of private-list macros is more likely to produce compiler issues.
- Dependencies: `<linux/list_private.h>`, KUnit, list macros.
- Integration role: ensures the private-list entry/iteration helper family compiles and can be invoked with a representative private-member layout.
- Risks: almost no runtime validation; it mainly proves API shape and macro expansion remain compilable.
- Study notes: if these helpers ever change signature expectations, this file should fail early at build time even without sophisticated runtime checks.
