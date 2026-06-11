## `sources/bpf-next/lib/tests/string_kunit.c`
Purpose: KUnit coverage for core string/memory helpers plus optional microbenchmarks. It exercises `memset16/32/64`, `strlen/strnlen`, `strchr/strrchr/strnchr`, `strspn/strcspn`, compare families (`strcmp`, `strncmp`, `strcasecmp`, `strncasecmp`), copy/concat helpers (`strscpy[_pad]`, `strcat`, `strncat`, `strlcat`), fixed-width conversions (`strtomem[_pad]`, `memtostr[_pad]`), and `strends`.

Important symbols/config: helper macros like `STRCMP_TEST_EXPECT_*`, `STRING_BENCH_BUF`, and `STRING_BENCH`; benchmark code is gated by `CONFIG_STRING_KUNIT_BENCH`. Memory sources vary deliberately (`kunit_kzalloc`, `vmalloc`) to hit alignment/page-boundary behavior.

Dependencies/integration: depends on KUnit, generic string APIs in `<linux/string.h>`, PRNG/ktime helpers for benchmarks, and `kunit_test_suites()` registration. It is a regression harness for libc-like kernel helpers, including ABI-relevant semantics such as truncation return codes and NUL padding.

Risks/study notes: tests are exhaustive in some dimensions and can be expensive; benchmark results are deterministic via `STRING_BENCH_SEED` but still architecture-sensitive. `strscpy_check()` is the most behavior-rich helper here, especially for `-E2BIG`, padding, and overflow-sentinel validation.

## `sources/bpf-next/lib/tests/test_bits.c`
Purpose: validates type width and runtime behavior of bit-mask helpers from `<linux/bits.h>`. It covers `BIT_U*`, `GENMASK*`, `GENMASK_U128`, and `GENMASK_INPUT_CHECK`.

Important symbols/config: `_Generic`-based `assert_type()` plus `static_assert()` enforce compile-time type correctness; `CONFIG_ARCH_SUPPORTS_INT128` gates the 128-bit cases. `TEST_GENMASK_FAILURES` marks intentionally invalid compile-time examples.

Dependencies/integration: integrates with KUnit for runtime checks and with the compiler for constant-expression/type validation. This file is mainly guarding macro contracts rather than executable library code.

Risks/study notes: the strongest checks are compile-time; runtime coverage is necessarily limited for macro misuse. The `TEST_GENMASK_FAILURES` block is documentation of forbidden inputs, not normally runnable test logic.

## `sources/bpf-next/lib/tests/test_fprobe.c`
Purpose: sanity tests for `fprobe` entry/exit instrumentation, symbol-pattern registration, per-probe private data, skip behavior, and multiple probes on one target. The target functions are indirect/noinline to keep them probeable.

Important symbols/config: `fp_entry_handler`, `fp_exit_handler`, `register_fprobe()`, `register_fprobe_syms()`, `entry_data_size`, and `nmissed`. `get_ftrace_location()` resolves the actual ftrace site via `kallsyms_lookup_size_offset()` and `ftrace_location_range()`.

Dependencies/integration: tied to ftrace/fprobe internals and KUnit. `fprobe_test_init()` seeds random input and captures target instruction pointers used by the handlers for correctness checks.

Risks/study notes: heavily execution-environment-dependent; preemption state and ftrace availability matter. `entry_return_value` demonstrates that nonzero entry return suppresses exit handling, which is a key semantic to remember.

## `sources/bpf-next/lib/tests/test_hash.c`
Purpose: regression tests for integer and string hash helpers from `<linux/hash.h>` and `<linux/stringhash.h>`. It checks equivalence between generic/arch variants and that k-bit hash APIs actually stay within k bits.

Important symbols/config: local generators `xorshift()`, `mod255()`, and `fill_buf()` create deterministic nonzero input; `test_int_hash()` validates `__hash_32`, `hash_32`, and `hash_64`; string-side checks compare `full_name_hash()` with `hashlen_string()`.

Dependencies/integration: depends on optional `HAVE_ARCH__HASH_32` and `HAVE_ARCH_HASH_64` for arch/generic comparison branches. The KUnit suite is also probing coverage quality by OR-ing results across many inputs and expecting all bits to appear.

Risks/study notes: `SIZE=256` makes the substring sweep cubic in work, so this is intentionally nontrivial. The OR-accumulation checks are useful for spotting degenerate hash behavior, not just equality bugs.

## `sources/bpf-next/lib/tests/test_kprobes.c`
Purpose: sanity tests for `kprobe`, `kprobes`, `kretprobe`, recursion/missed counts, and stacktrace correctness through kretprobe trampolines. It covers both single and batched registration APIs.

Important symbols/config: `kp`, `kp2`, `kp_missed`, `rp`, `rp2`, and optionally `rp3/rp4` under `CONFIG_ARCH_CORRECT_STACKTRACE_ON_KRETPROBE`. `kprobes_test_init()` wires function pointers to noinline targets and seeds randomized input.

Dependencies/integration: built on kprobes/kretprobes, stacktrace helpers, random input, and KUnit. The stacktrace cases also depend on whether the test is built as a module and whether the arch promises correct unwinding through kretprobe trampolines.

Risks/study notes: runtime behavior is highly arch/config sensitive; recursion accounting (`nmissed == 2`) is a subtle contract being asserted. The commented-out assertion in `test_stacktrace_on_nested_kretprobe()` suggests historical fragility or nonuniform behavior.

## `sources/bpf-next/lib/tests/test_linear_ranges.c`
Purpose: KUnit checks for `linear_range` helpers using two hand-crafted selector/value ranges. It verifies selector-to-value, value-to-selector (high/low), and total cardinality.

Important symbols/config: test fixtures are built with `LINEAR_RANGE(...)` into `testr[]`; range metadata macros keep expected values explicit. Functions under test are `linear_range_get_value_array()`, `linear_range_get_selector_high()`, `linear_range_get_selector_low_array()`, and `linear_range_values_in_range_array()`.

Dependencies/integration: depends only on `<linux/linear_range.h>` and KUnit. It acts as a focused contract check for drivers that encode voltage/current/etc. tables as linear ranges.

Risks/study notes: coverage is intentionally selective rather than exhaustive, matching the long comment’s philosophy. Boundary behavior matters most here: below-min, above-max, and “found=false but return 0” semantics.

## `sources/bpf-next/lib/tests/test_list_sort.c`
Purpose: validates `list_sort()` correctness, stability, and structural integrity on a long randomized linked list. The chosen length is shaped to exercise multiple merge cases in the implementation.

Important symbols/config: `struct debug_el` wraps `list_head` with poison fields and serial numbers; `cmp()` uses `check()` to validate element identity and canary preservation during sort callbacks. `TEST_LIST_LEN` and serial ordering are used to assert stable ordering for equal keys.

Dependencies/integration: depends on `list_sort`, linked-list helpers, KUnit-managed allocations, and kernel random helpers. `test->priv` stores the authoritative element table so the comparator can detect phantom/corrupted nodes.

Risks/study notes: comparator returns `ela->value - elb->value`, which is acceptable here given bounded random values but is a pattern worth treating carefully elsewhere. This test is useful for studying list-sort stability guarantees, not just ascending order.

## `sources/bpf-next/lib/tests/test_ratelimit.c`
Purpose: regression tests for `___ratelimit()` in both simple timing and multithreaded stress scenarios. The smoke test checks interval/burst semantics; the stress test checks accounting consistency under contention.

Important symbols/config: `DEFINE_RATELIMIT_STATE(testrl, TESTRL_INTERVAL, 3)`, `stressrl = RATELIMIT_STATE_INIT_FLAGS(..., RATELIMIT_MSG_ON_RELEASE)`, and worker struct `stress_kthread`. Stress duration and thread count are driven by `HZ` and `cpu_online_mask`.

Dependencies/integration: depends on ratelimit core, KUnit, scheduler timeouts, kernel threads, and CPU topology. The stress child calls `ratelimit_state_reset_miss()` to fold missed counts back into observable test results.

Risks/study notes: this suite is slow and timing-sensitive by design; it is marked with `KUNIT_CASE_SLOW`. Global mutable state (`doneflag`, static ratelimit state) means isolation assumptions matter if reused or reordered.

## `sources/bpf-next/lib/tests/test_sort.c`
Purpose: basic regression test for array `sort()`. It populates integer arrays with deterministic pseudo-random sequences and checks ascending order after full and partial sorts.

Important symbols/config: `cmpint()` is the comparator; `TEST_LEN` controls input size. The second half intentionally sorts only `TEST_LEN - 1` items to exercise non-full-array handling.

Dependencies/integration: depends on `sort.h`, KUnit allocation helpers, and no extra subsystem hooks. This is a lightweight correctness check rather than a deep algorithmic test.

Risks/study notes: `cmpint()` uses subtraction and would overflow on unconstrained ints; values here are bounded by the small modulus, so the test remains safe. Coverage is minimal: no stability, duplicate-heavy, or adversarial patterns.

## `sources/bpf-next/lib/tests/usercopy_kunit.c`
Purpose: KUnit coverage for usercopy primitives and adjacent helpers: `copy_to_user`, `copy_from_user`, `get_user`, `put_user`, `check_zeroed_user`, and `copy_struct_from_user`. It validates both legitimate and intentionally invalid kernel/userspace crossings.

Important symbols/config: `usercopy_test_priv` stores a kernel buffer and a user mapping created by `kunit_vm_mmap()`. `TEST_U64` is selectively enabled by architecture/MMU rules because 32-bit support for 64-bit `get_user/put_user` is inconsistent.

Dependencies/integration: depends on MMU-backed user mappings, uaccess APIs, KUnit, and architecture address-space semantics. `usercopy_test_init()` is critical: it skips entirely on non-MMU systems and prepares the user VMA used by all cases.

Risks/study notes: invalid-copy tests are intentionally conservative and skip some explosive cases under SMAP/PAN-style protections. The most ABI-relevant checks are zero-on-failure behavior for `copy_from_user` and size-compatibility semantics in `copy_struct_from_user`.

## `sources/bpf-next/lib/tests/util_macros_kunit.c`
Purpose: tests `find_closest()` and `find_closest_descending()` across many sorted arrays and target ranges. The suite is designed around range partitions rather than pointwise assertions.

Important symbols/config: `FIND_CLOSEST_RANGE_CHECK` and `FIND_CLOSEST_DESC_RANGE_CHECK` macros compress repetitive assertions. Arrays cover powers-of-two, arithmetic progressions, mixed signed values, and the specific oversampling table that motivated the test.

Dependencies/integration: depends on `<linux/util_macros.h>` and KUnit only. This is a targeted regression net for helper behavior expected by drivers that choose nearest supported settings.

Risks/study notes: the helpers assume sorted input; these tests verify behavior across ascending and descending orders but do not defend against unsorted arrays. The commentary flags that even “simple monotonic” arrays should remain valid inputs.

## `sources/bpf-next/lib/tests/uuid_kunit.c`
Purpose: parses known-good and known-bad UUID/GUID strings and compares against expected binary layouts. It separately tests little-endian GUID parsing and big-endian UUID parsing.

Important symbols/config: `struct test_uuid_data`, `GUID_INIT`, `UUID_INIT`, `guid_parse()`, `uuid_parse()`, and the invalid string table. The distinction between `.le` and `.be` encodings is the key correctness target.

Dependencies/integration: depends on `<linux/uuid.h>` plus KUnit. It is a direct regression companion to `lib/uuid.c`.

Risks/study notes: invalid coverage is format-oriented only; it does not test random generation or case variations. The section is especially useful for studying index-mapping differences between GUID and UUID byte order.

## `sources/bpf-next/lib/textsearch.c`
Purpose: core registry/lifecycle layer for pluggable text-search algorithms. It manages algorithm registration, lookup, module pinning, configuration preparation/destruction, and a convenience path for linear buffers.

Important symbols/config: global `ts_ops` list protected by `ts_mod_lock` and traversed under RCU; `textsearch_register()`, `textsearch_unregister()`, `textsearch_prepare()`, `textsearch_destroy()`, and `textsearch_find_continuous()`. `TS_AUTOLOAD` optionally triggers `request_module("ts_%s", algo)`.

Dependencies/integration: this is the integration point for algorithms like `bm`, `fsm`, and `kmp` via `struct ts_ops`. `textsearch_find_continuous()` installs `get_linear_data()` into `conf->get_next_block`, bridging linear callers into the generic block-driven search API.

Risks/study notes: module refcount handling is central; lookup acquires `owner`, destroy releases it. `textsearch_unregister()` uses `list_del_rcu()` but does not call `synchronize_rcu()`, so correct teardown depends on surrounding module/lifetime rules outside this file.

## `sources/bpf-next/lib/timerqueue.c`
Purpose: ordered timer-queue primitives built on cached rbtrees. It provides add/delete/iteration for expiration-ordered timer nodes plus a linked-node variant.

Important symbols/config: `timerqueue_add()`, `timerqueue_del()`, `timerqueue_iterate_next()`, and `timerqueue_linked_add()`. Ordering is defined only by `expires` via `__timerqueue_less()` and `__tq_linked_less()`.

Dependencies/integration: depends on `timerqueue.h`, `rbtree.h`, and external serialization; the header comment explicitly states no locking is performed here. `rb_add_cached()`/`rb_erase_cached()` make earliest-timer access efficient for higher-level timer subsystems.

Risks/study notes: duplicate expiration ordering is whatever the rb helpers provide; this file does not define stability beyond strict less-than. Callers must respect node state (`RB_EMPTY_NODE`) or they will hit `WARN_ON_ONCE()`.

## `sources/bpf-next/lib/trace_readwrite.c`
Purpose: defines and exports MMIO read/write tracepoint logging shims. When enabled, drivers or helpers can call `log_*_mmio()` to emit rwmmio trace events.

Important symbols/config: code exists only under `CONFIG_TRACE_MMIO_ACCESS`; exported functions are `log_write_mmio`, `log_post_write_mmio`, `log_read_mmio`, and `log_post_read_mmio`. `CREATE_TRACE_POINTS` plus `<trace/events/rwmmio.h>` instantiates the tracepoints.

Dependencies/integration: integrates tracing, ftrace-style tracepoints, and MMIO instrumentation call sites. It exports both function symbols and tracepoint symbols for consumers/modules.

Risks/study notes: no behavior exists when the config is off, so callers must be compiled accordingly. This file is intentionally thin; most semantics live in the trace event definition and the instrumentation sites elsewhere.

## `sources/bpf-next/lib/ts_bm.c`
Purpose: Boyer-Moore implementation for the textsearch framework. It optimizes typical substring search using bad-character and good-suffix shift tables.

Important symbols/config: private state `struct ts_bm` stores normalized pattern, `bad_shift[256]`, and flexible-array `good_shift[]`; entry points are `bm_init()`, `bm_find()`, `bm_get_pattern()`, and `bm_get_pattern_len()`. `TS_IGNORECASE` uppercases the stored pattern and updates bad-shift entries for lowercase variants.

Dependencies/integration: registers itself as `bm` via `textsearch_register()` in module init and relies on `struct ts_config`/`ts_state` from the core API. Search consumes data block-by-block through `conf->get_next_block`.

Risks/study notes: the file explicitly documents a major limitation: matches spanning block boundaries are not found. `bm_init()` includes overflow-safe sizing and rejects zero-length patterns, which is important because the search starts from `patlen - 1`.

## `sources/bpf-next/lib/ts_fsm.c`
Purpose: finite-state-machine textsearch algorithm driven by token descriptors rather than literal strings. It supports character classes and recurrence modes such as single, optional, repeated, and head-ignore.

Important symbols/config: `struct ts_fsm`, `token_map`, large `token_lookup_tbl`, `match_token()`, `fsm_find()`, and `fsm_init()`. Token semantics come from `TS_FSM_*` enums in `<linux/textsearch_fsm.h>`; `TS_IGNORECASE` is explicitly rejected.

Dependencies/integration: registers as algorithm name `fsm` with the textsearch core. Matching proceeds over caller-provided data blocks and uses `state->offset` for multi-call continuation.

Risks/study notes: matching logic is compact but subtle, especially `TS_FSM_ANY`, `TS_FSM_MULTI`, and `TS_FSM_HEAD_IGNORE`. It is “naive” in the sense that it does not precompute a dense automaton; performance and backtracking behavior are driven by token ordering and strict/non-strict mode.

## `sources/bpf-next/lib/ts_kmp.c`
Purpose: Knuth-Morris-Pratt implementation for textsearch, designed for linear-time matching including across fragmented input. It uses a prefix table instead of BM-style shift tables.

Important symbols/config: `struct ts_kmp` with `pattern`, `pattern_len`, and `prefix_tbl[]`; `compute_prefix_tbl()`, `kmp_init()`, `kmp_find()`, and pattern accessors. `TS_IGNORECASE` uppercases comparisons and the stored pattern.

Dependencies/integration: registers as `kmp` through `textsearch_register()` and uses the same block-oriented `get_next_block` interface as other algorithms. `state->offset` is updated to the end of the matched occurrence so `textsearch_next()` can resume.

Risks/study notes: `kmp_find()` preserves `q` across blocks, which is the key reason it can match across boundaries unlike BM. Initialization carefully rejects zero-length patterns and checks allocation-size overflow for the flexible layout.

## `sources/bpf-next/lib/ubsan.c`
Purpose: runtime reporting layer for UBSAN violations in the kernel. It either maps trap codes to human-readable strings or, in non-trap mode, formats detailed reports for specific sanitizer handlers.

Important symbols/config: `report_ubsan_failure()` is built only under `CONFIG_UBSAN_TRAP` or `CONFIG_UBSAN_KVM_EL2`; the bulk of handler implementations is under `!CONFIG_UBSAN_TRAP`. Core helpers include `suppress_report()`, `ubsan_prologue()`, `ubsan_epilogue()`, type/value decoding helpers, and exported `__ubsan_handle_*` entry points matching Clang ABI.

Dependencies/integration: depends on definitions from local [`ubsan.h`](#) and kernel reporting facilities (`pr_err`, stack dump, `check_panic_on_warn`). It also integrates with KUnit via `kunit_fail_current_test()` so sanitizer hits fail the current test immediately.

Risks/study notes: duplicate suppression uses a “reported” bit embedded in source-location fields, which is endian-sensitive and carefully masked. Several handlers temporarily widen user-access permissions with `user_access_save/restore()`, which matters when formatting bad pointers/values in fault-prone contexts.

## `sources/bpf-next/lib/ubsan.h`
Purpose: local ABI header for kernel-side UBSAN runtime handlers and metadata structures. It mirrors Clang sanitizer handler numbering and payload layouts closely enough for compiler-emitted calls.

Important symbols/config: `enum ubsan_checks`, type/location/data structs, `s_max/u_max` typedefs, and `ubsan_linkage` workaround for old Clang on `CONFIG_X86_32`. Declares all exported `__ubsan_handle_*` functions consumed by compiler instrumentation.

Dependencies/integration: included by `ubsan.c` and any code needing trap-code string mapping or handler declarations. The comment explicitly ties the enum ordering to Clang’s `SanitizerHandler` ABI.

Risks/study notes: enum drift against compiler versions would be catastrophic for trap decoding. The `ubsan_linkage` calling-convention shim is ABI-critical on affected 32-bit x86 + old Clang combinations.

## `sources/bpf-next/lib/ucmpdi2.c`
Purpose: provides `__ucmpdi2`, a libgcc-style helper for comparing 64-bit unsigned integers on targets that need compiler runtime support. It returns tri-state values rather than a boolean.

Important symbols/config: `DWunion` from `<linux/libgcc.h>` is used to split high/low words; return values are `0` for `<`, `2` for `>`, and `1` for `==`. The symbol is marked `notrace` and exported.

Dependencies/integration: this is compiler-runtime plumbing, not a general library API. It satisfies ABI expectations for generated code that references `__ucmpdi2`.

Risks/study notes: callers must know the libgcc return convention; it is not the usual `strcmp`-style negative/zero/positive. Endianness/word layout are abstracted by `DWunion`, so correctness depends on that header contract.

## `sources/bpf-next/lib/ucs2_string.c`
Purpose: UCS-2 string helpers for length, size, copy, compare, and UTF-8 conversion. It is the wide-character analogue of several byte-string utilities.

Important symbols/config: `ucs2_strnlen`, `ucs2_strlen`, `ucs2_strsize`, `ucs2_strscpy`, `ucs2_strncmp`, `ucs2_utf8size`, and `ucs2_as_utf8`. `ucs2_strscpy()` mirrors `strscpy()` semantics, including `-E2BIG` on zero size or truncation.

Dependencies/integration: depends on `<linux/ucs2_string.h>` and exports symbols for firmware/EFI/filesystem-style users that manipulate UCS-2. UTF-8 conversion is manual and limited to UCS-2 code units.

Risks/study notes: no surrogate-pair or full Unicode handling exists here; this is 16-bit UCS-2, not UTF-16-aware text processing. `ucs2_as_utf8()` returns bytes written and NUL-terminates only if space remains.

## `sources/bpf-next/lib/union_find.c`
Purpose: minimal disjoint-set / union-find implementation with path compression and union by rank. It exposes only `uf_find()` and `uf_union()`.

Important symbols/config: `struct uf_node` is external in `<linux/union_find.h>`; `uf_find()` compresses by halving (`node->parent = parent->parent`) while walking upward. `uf_union()` merges roots by `rank`, incrementing on ties.

Dependencies/integration: standalone algorithmic helper with no locking or allocation logic. Intended as a generic library primitive for callers that manage node lifetimes themselves.

Risks/study notes: nodes must be initialized so `parent == self` and rank is sane; this file does not validate inputs. The path-compression strategy is iterative and lightweight, good for kernel stack discipline.

## `sources/bpf-next/lib/usercopy.c`
Purpose: out-of-line wrappers for usercopy plus the implementation of `check_zeroed_user()`. It centralizes non-inline entry points when arches do not provide inline-only copies.

Important symbols/config: `_copy_from_user`, `_copy_to_user`, and `check_zeroed_user`. `check_zeroed_user()` aligns the start address to machine word boundaries, uses `user_read_access_begin()` plus `unsafe_get_user()`, masks irrelevant leading/trailing bytes, and returns `1/0/-EFAULT`.

Dependencies/integration: depends on uaccess, speculation/instrumentation headers, and word-mask helpers. The KUnit suite in `usercopy_kunit.c` directly targets the semantics implemented here.

Risks/study notes: the function’s contract is intentionally boolean-like with `-EFAULT`, not a byte index. Alignment masking is the key detail: it can safely inspect partial words without false positives outside the requested range.

## `sources/bpf-next/lib/uuid.c`
Purpose: unified UUID/GUID generation, validation, and parsing. It exports null constants, random generators, string validation, and binary parsing for both layout conventions.

Important symbols/config: `guid_null`, `uuid_null`, `guid_index`, `uuid_index`, `generate_random_uuid`, `generate_random_guid`, `guid_gen`, `uuid_gen`, `uuid_is_valid`, `guid_parse`, and `uuid_parse`. Random generators set version 4 and DCE variant bits at different byte offsets for GUID vs UUID layouts.

Dependencies/integration: depends on randomness, hex parsing, and public `<linux/uuid.h>` types. Parsing funnels through `__uuid_parse()` with index tables defining byte order.

Risks/study notes: `uuid_is_valid()` only validates the 36-character format and hex content; it does not check version/variant semantics. The byte-index tables are the core endian/layout distinction and are what the KUnit tests are really defending.

## `sources/bpf-next/lib/vdso/Kconfig`
Purpose: Kconfig surface for generic vDSO support flags. It declares shared feature toggles used by architectures that opt into the generic implementation.

Important symbols/config: `HAVE_GENERIC_VDSO`, `GENERIC_GETTIMEOFDAY`, `GENERIC_VDSO_OVERFLOW_PROTECT`, and `VDSO_GETRANDOM`. These are capability/config-selection points, not user-facing logic.

Dependencies/integration: guarded by `if HAVE_GENERIC_VDSO`; architectures select these to build the matching code under `lib/vdso/`. Help text documents required fallback implementations and the overflow-protection tradeoff.

Risks/study notes: `GENERIC_VDSO_OVERFLOW_PROTECT` explicitly adds a hot-path branch for safety. This file is central for understanding why later vDSO C files compile partially or fully.

## `sources/bpf-next/lib/vdso/Makefile`
Purpose: build glue for generic vDSO support data storage. It currently contributes `datastore.o` when `CONFIG_HAVE_GENERIC_VDSO` is enabled.

Important symbols/config: single rule `obj-$(CONFIG_HAVE_GENERIC_VDSO) += datastore.o`. Other vDSO objects are likely built elsewhere; this file only reflects the visible subset.

Dependencies/integration: tied directly to `Kconfig`’s `HAVE_GENERIC_VDSO`. It ensures the shared data-page backend is present when generic vDSO support is compiled.

Risks/study notes: this file is intentionally narrow; do not infer the full vDSO object graph from it alone. In this subset, `datastore.c` is the only build product explicitly wired here.

## `sources/bpf-next/lib/vdso/datastore.c`
Purpose: allocates, initializes, and faults in shared vDSO data pages (`[vvar]`) for time, RNG, and optional arch-specific data. It turns static initdata into runtime pages that can be mapped to userspace.

Important symbols/config: `vdso_initdata`, exported pointers `vdso_k_time_data`, `vdso_k_rng_data`, `vdso_k_arch_data`, `vdso_setup_data_pages()`, `vvar_fault()`, `vdso_vvar_mapping`, and `vdso_install_vvar_mapping()`. Feature blocks are gated by `CONFIG_GENERIC_GETTIMEOFDAY`, `CONFIG_VDSO_GETRANDOM`, and `CONFIG_ARCH_HAS_VDSO_ARCH_DATA`.

Dependencies/integration: depends on VDSO datapage layout constants, MM fault handling, time namespaces, and special VM mappings. `vvar_fault()` is the core integration point between kernel-maintained data pages and user mappings.

Risks/study notes: the comment explicitly rejects folios because time namespaces can reorder pages in userspace mappings. `split_page()` refcounting is important because pages are later mapped individually rather than as a compound allocation.

## `sources/bpf-next/lib/vdso/getrandom.c`
Purpose: generic vDSO implementation of `getrandom()` using a userspace fast-key-erasure ChaCha20 design backed by shared kernel RNG metadata. It falls back to the syscall when flags/state/entropy readiness do not allow the vDSO path.

Important symbols/config: `__cvdso_getrandom_data()` is the core routine; `memcpy_and_zero_src()` preserves forward secrecy by zeroing consumed batch bytes; `struct vgetrandom_state` and `struct vdso_rng_data` drive per-thread state and kernel generation tracking. Special probe mode is triggered by `buffer==NULL`, `len==0`, `flags==0`, `opaque_len==~0UL`.

Dependencies/integration: depends on vDSO datapage accessors, arch ChaCha helpers, syscall fallbacks from `<asm/vdso/getrandom.h>`, and mmap contract details exposed through `vgetrandom_opaque_params`. It integrates tightly with kernel RNG reseed generations via shared memory barriers.

Risks/study notes: page-boundary rules for `opaque_state` are strict because droppable pages can be zeroed asynchronously. Reentrancy protection is deliberately limited to same-thread signal interruption; concurrent multi-CPU use of one state object is not safe without external locking.

## `sources/bpf-next/lib/vdso/gettimeofday.c`
Purpose: generic vDSO implementations for `clock_gettime`, `gettimeofday`, `time`, and `clock_getres`, including coarse, high-resolution, raw, aux-clock, and time-namespace handling. It is the central generic fast-path for userspace time queries.

Important symbols/config: `vdso_calc_ns`, `vdso_delta_ok`, `vdso_set_timespec`, `vdso_get_timestamp`, `do_hres`, `do_coarse`, `do_aux`, `__cvdso_clock_gettime_common`, `__cvdso_gettimeofday_data`, and optional 32-bit compatibility entry points. Behavior is shaped by `CONFIG_GENERIC_VDSO_OVERFLOW_PROTECT`, `BUILD_VDSO32`, `VDSO_HAS_TIME`, `VDSO_HAS_CLOCK_GETRES`, and arch hooks from `<asm/vdso/gettimeofday.h>`.

Dependencies/integration: depends on the shared `vdso_time_data` layout, arch cycle-counter readers, seqlock-style retry helpers, and syscall fallback stubs from `<vdso/vsyscall.h>`. It is tightly coupled to the datastore/vvar mapping code that exposes the time data to userspace.

Risks/study notes: correctness is dominated by sequence/retry rules and namespace redirection via `vdso_read_begin_timens()`. Overflow protection is optional; when enabled it adds a branch to avoid bad multiplication in the hot path, otherwise the fast path assumes sane deltas.
