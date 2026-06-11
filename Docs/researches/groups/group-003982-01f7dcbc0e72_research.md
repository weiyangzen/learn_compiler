## `sources/bpf-next/lib/scatterlist.c`
- Purpose: core scatter/gather list support for the kernel: counting entries, allocating/freeing chained `sg_table`s, building SGs from pages/iterators, iterating page mappings, and copying/zeroing through SGs.
- Important symbols: `sg_nents*()`, `sg_last()`, `sg_init_table()/sg_init_one()`, `__sg_alloc_table()/__sg_free_table()`, `sg_alloc_table_from_pages_segment()`, `sg_alloc_append_table_from_pages()`, `sg_miter_*()`, `sg_copy_*()`, `extract_iter_to_sg()`. `sg_kmalloc()/sg_kfree()` hide special handling for `SG_MAX_SINGLE_ALLOC`.
- Dependencies/config: tightly coupled to `linux/scatterlist.h` conventions (`sg_next`, chain markers, `sg_dma_len`, `sg_set_page`), memory allocators, highmem mapping (`kmap*`/`kunmap*`), `iov_iter`, folio/xarray iterators, and `CONFIG_SGL_ALLOC` / `CONFIG_ARCH_NO_SG_CHAIN`.
- Integration role: foundational plumbing used by DMA, block, net, filesystem, and userspace-I/O paths; also bridges `iov_iter` abstractions into SG tables for lower layers.
- Risks: many edge conditions are correctness-critical: chain entry accounting, preallocated first chunk semantics, `max_segment` page alignment, restoring previous length on append failure, and iterator cleanup for pinned user pages. Mapped vs physical split between `sg->length` and `sg_dma_len()` is a recurring study point.
- Study notes: trace the lifecycle `__sg_alloc_table()` -> use/chaining -> `__sg_free_table()` first. Then study `sg_miter_*()` state transitions (`__offset`, `__remaining`, `consumed`) and finally the iterator extraction helpers, which differ mainly by ownership/pinning model.

## `sources/bpf-next/lib/seq_buf.c`
- Purpose: bounded sequential buffer writer, similar to `seq_file` but usable as an in-memory formatting scratchpad.
- Important symbols: `seq_buf_vprintf()/printf()`, `seq_buf_puts()/putc()/putmem()/putmem_hex()`, `seq_buf_path()`, `seq_buf_to_user()`, `seq_buf_hex_dump()`, and `seq_buf_do_printk()`. Overflow is tracked via `seq_buf_set_overflow()`.
- Dependencies/config: uses `vsnprintf`, `bstr_printf` under `CONFIG_BINARY_PRINTF`, VFS path helpers (`d_path`, `mangle_path`), `copy_to_user`, and `hex_dump_to_buffer`.
- Integration role: utility layer for tracing, debug output, proc/sysfs style formatting, and safe deferred string assembly without open-coded buffer arithmetic.
- Risks: APIs intentionally preserve NUL-termination expectations inconsistently across helpers; callers must check overflow state or return `-1`. `seq_buf_putc()` only checks one byte of capacity, so string-style consumers still rely on higher-level NUL management.
- Study notes: the file is mostly thin wrappers around “format/copy if space remains” logic. Focus on how `s->len` is advanced and how helpers distinguish raw byte content versus string content.

## `sources/bpf-next/lib/sg_pool.c`
- Purpose: pre-sized mempool-backed allocator for scatterlist chunks used by chained SG tables in atomic contexts.
- Important symbols: `struct sg_pool`, static `sg_pools[]`, `sg_pool_index()`, `sg_alloc_table_chained()`, `sg_free_table_chained()`, and init-time `sg_pool_init()`.
- Dependencies/config: depends on `SG_CHUNK_SIZE` compile-time bounds, slab caches, mempools, and `__sg_alloc_table()/__sg_free_table()` from the scatterlist core.
- Integration role: specialized allocator path for callers that need predictable SG allocation under pressure, especially where `GFP_ATOMIC` matters.
- Risks: `nents_first_chunk` semantics are subtle, especially the special case where `<= 1` disables use of caller-provided first chunk. Pool sizing is compile-time constrained; mis-sized chunk expectations would break indexing or trigger `BUG_ON`.
- Study notes: read alongside `scatterlist.c`; this file is essentially an allocator policy wrapper around the generic SG chaining machinery.

## `sources/bpf-next/lib/sg_split.c`
- Purpose: split one scatterlist into multiple smaller SG lists, preserving physical and optionally DMA-mapped segmentation.
- Important symbols: `struct sg_splitter`, `sg_calculate_split()`, `sg_split_phys()`, `sg_split_mapped()`, and exported `sg_split()`.
- Dependencies/config: relies on `sg_nents()`, `sg_next()`, `sg_dma_len()`, `sg_dma_address()`, and plain slab allocation for per-split output arrays.
- Integration role: helper for subsystems that need to partition a larger SG transaction into smaller requests without copying data.
- Risks: two-pass logic is easy to misuse mentally: first compute physical segmentation, then recompute mapped segmentation if `in_mapped_nents` is non-zero. The caller owns freeing each `out[i]`. Any mismatch between physical and DMA view can create incorrect output lengths if studied superficially.
- Study notes: the key abstraction is that each split stores its starting SG, initial skip, SG count, and truncated final length; actual copying is a replay of that plan.

## `sources/bpf-next/lib/siphash.c`
- Purpose: kernel implementation of SipHash PRF and HalfSipHash variants, including aligned/unaligned byte-stream hashing and fixed-arity integer helpers.
- Important symbols: `PREAMBLE`/`POSTAMBLE`, `__siphash_aligned()/unaligned()`, `siphash_{1,2,3,4}u64`, `siphash_{1,3}u32`, and `hsiphash_*` families with architecture-dependent implementations.
- Dependencies/config: depends on `linux/siphash.h` constants/permutation macros, endian/unaligned access helpers, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, `CONFIG_DCACHE_WORD_ACCESS`, and `BITS_PER_LONG`.
- Integration role: common keyed hashing primitive for hashtables and short-message integrity/randomization use cases across the kernel.
- Risks: security properties differ by variant: SipHash2-4 is the secure PRF path, while HalfSipHash1-3 / SipHash1-3 here are explicitly weaker and only suitable for hashtable-style use. The 64-bit build aliases HalfSipHash to SipHash1-3 for performance, so ABI/API consumers must not assume identical internal structure across architectures.
- Study notes: most code duplication comes from tail-byte loading and 32-bit vs 64-bit state width. The fixed-arity helpers are just manually inlined message schedules around the same round macros.

## `sources/bpf-next/lib/smp_processor_id.c`
- Purpose: debug implementation for catching illegal `smp_processor_id()`-style CPU-local access in preemptible contexts.
- Important symbols: `check_preemption_disabled()`, `debug_smp_processor_id()`, and `__this_cpu_preempt_check()`.
- Dependencies/config: depends on scheduler state (`preempt_count`, `current->migration_disabled`, `system_state`), IRQ state, percpu-thread detection, and no-instrumentation sections.
- Integration role: diagnostics path used when debug/preemption checks are enabled to warn about unsafe CPU-local assumptions.
- Risks: recursion avoidance is explicit via `preempt_disable_notrace()` and instrumentation guards. Any change here must preserve “warn without causing more tracing/preemption trouble”.
- Study notes: the function is mostly a whitelist of contexts where raw CPU ID use is valid; understanding those exemptions is more important than the printing code.

## `sources/bpf-next/lib/sort.c`
- Purpose: generic kernel heapsort implementation with optional custom swap and a `cond_resched()`-enabled nonatomic variant.
- Important symbols: `sort_r()`, `sort_r_nonatomic()`, `sort()`, `sort_nonatomic()`, `__sort_r()`, `do_cmp()`, `do_swap()`, and alignment-based swap helpers `swap_words_64/32` and `swap_bytes`.
- Dependencies/config: uses generic comparator/swap callback typedefs from `linux/sort.h`, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, `CONFIG_64BIT`, and scheduler `cond_resched()`.
- Integration role: standard in-kernel sort utility intended to avoid recursion and worst-case quicksort behavior.
- Risks: comparator must satisfy antisymmetry/transitivity; otherwise heapsort correctness falls apart. The `swap_func` special sentinels (`SWAP_WORDS_*`, `SWAP_WRAPPER`) are compact but subtle and worth reading carefully.
- Study notes: this is a bottom-up heapsort, not textbook recursive heapify. Focus on the heap invariants in `__sort_r()` and the branch-free `parent()` helper for byte-offset indexing.

## `sources/bpf-next/lib/stackdepot.c`
- Purpose: deduplicated storage for stack traces, indexed by compact handles, with optional reference-counted lifetime and freelist reuse.
- Important symbols: boot/init paths `stack_depot_early_init()` / `stack_depot_init()`, save/fetch/put APIs, internal pool management (`depot_init_pool`, `depot_pop_free_pool`, `depot_alloc_stack`), hash lookup `find_stack()`, and handle bit helpers.
- Dependencies/config: heavy interaction with `jhash2`, RCU lists, raw spinlocks, refcounting, memblock/kvalloc, KASAN/KMSAN, debugfs, and boot params `stack_depot_disable` / `stack_depot_max_pools`.
- Integration role: shared infrastructure for sanitizers, memory debugging, and any subsystem that wants compact deduplicated stack ownership records.
- Risks: concurrency is the main complexity: lockless lookup + locked insertion, RCU-safe removal, freelist reuse only after grace-period polling, and different behavior for persistent vs refcounted records. NMI/non-spinning callers can fail to insert and fall back to best effort.
- Study notes: separate the model into three parts: hash table of unique records, pool allocator for backing memory, and refcount/freelist lifecycle. The handle encodes pool index plus aligned offset, so record placement is part of the ABI.

## `sources/bpf-next/lib/stmp_device.c`
- Purpose: reset helper for STMP hardware blocks by manipulating soft-reset and clock-gate bits in a register block.
- Important symbols: `stmp_clear_poll_bit()` and exported `stmp_reset_block()`, with `STMP_MODULE_CLKGATE` and `STMP_MODULE_SFTRST`.
- Dependencies/config: MMIO accessors (`readl`/`writel`), `udelay`, and register layout macros from `linux/stmp_device.h` such as `STMP_OFFSET_REG_CLR/SET`.
- Integration role: small SoC-specific utility reused by drivers for Freescale/STMP-style peripheral reset sequencing.
- Risks: timeout-based polling is fixed and small; hardware timing quirks could surface here. The sequence order matters: clear reset, clear gate, assert reset, wait for gate, then deassert/reset cleanup.
- Study notes: treat this as encoded hardware protocol, not generic reset logic. Any reordering would likely break silicon expectations.

## `sources/bpf-next/lib/string.c`
- Purpose: generic fallback implementations for common C string/memory primitives and some kernel-specific helpers like `sized_strscpy()` and `memchr_inv()`.
- Important symbols: many libc-style exports (`str*`, `mem*`), plus `sized_strscpy()`, `stpcpy()`, and `memchr_inv()`. Most are conditionally compiled under `__HAVE_ARCH_*` guards.
- Dependencies/config: architecture headers for page size, word-at-a-time scanning, unaligned access, `CONFIG_DCACHE_WORD_ACCESS`, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, and `CONFIG_KMSAN`.
- Integration role: baseline implementation when architecture-specific optimized versions are absent; also supplies semantics that fortify and other wrappers build on.
- Risks: semantics are intentionally low-level and sometimes unsafe by design (`strcpy`, `stpcpy`, `strlcat` assumes destination length invariant). `sized_strscpy()` has tricky fast-path constraints around alignment, page boundaries, and KMSAN.
- Study notes: most functions are straightforward reference implementations; the dense part worth studying is `sized_strscpy()` and the fast `memcmp()`/`memchr_inv()` word-at-a-time behavior.

## `sources/bpf-next/lib/string_helpers.c`
- Purpose: higher-level string formatting/parsing/escaping helpers beyond libc-like primitives.
- Important symbols: `string_get_size()`, `parse_int_array*()`, `string_unescape()`, `string_escape_mem()`, `kstrdup_quotable*()`, `kasprintf_strarray()/kfree_strarray()`, `skip_spaces()`, `strim()`, `sysfs_streq()`, `match_string()`, `strreplace()`, `memcpy_and_pad()`, and fortify reporting helpers under `CONFIG_FORTIFY_SOURCE`.
- Dependencies/config: generic kernel formatting, allocators, usercopy helpers, device-managed resources, and KUnit headers only for local test/bug support includes.
- Integration role: shared utility layer for sysfs/proc parsing, safe logging, string normalization, and small managed-allocation patterns.
- Risks: escaping/unescaping behavior is flag-order dependent; `ESCAPE_NAP/NP/NA` precedence matters. `parse_int_array()` returns arrays with count stored at index 0 by `get_options()` convention, which callers must know.
- Study notes: split the file mentally into formatting/parsing helpers, escape/unescape state machines, and convenience allocators. The fortify section is reporting glue, not core string manipulation.

## `sources/bpf-next/lib/strncpy_from_user.c`
- Purpose: copy a NUL-terminated string from userspace into kernel memory while returning the copied length and tolerating faults.
- Important symbols: internal `do_strncpy_from_user()` and exported `strncpy_from_user()`.
- Dependencies/config: user access primitives (`unsafe_get_user`, masked/user read access windows), KASAN/object-size checks, `should_fail_usercopy()`, `TASK_SIZE_MAX`, and word-at-a-time zero detection.
- Integration role: standard kernel ingress helper for stable user-string copies; preferred over length-probing APIs because it copies and validates in one pass.
- Risks: the fast aligned path intentionally masks bytes after the terminating NUL before storing, to avoid post-NUL garbage becoming observable in opaque consumers like BPF map keys. Fault behavior may leave partial data in `dst`.
- Study notes: the two limits matter: `count` is caller-requested maximum, `max` is address-space accessible range. Error handling distinguishes “truncated by count” from true address fault.

## `sources/bpf-next/lib/strnlen_user.c`
- Purpose: measure user string length including terminating NUL, with fault handling and bounded probing.
- Important symbols: `do_strnlen_user()` and exported `strnlen_user()`.
- Dependencies/config: same user-access machinery and word-at-a-time zero detection family as `strncpy_from_user.c`.
- Integration role: legacy/helper API for callers that insist on measuring user strings before copying.
- Risks: the file itself warns this API is usually a bad idea because userspace can change the string concurrently. Return convention is nonstandard: `0` on exception, `count+1` if too long, otherwise length including NUL.
- Study notes: unlike `strncpy_from_user()`, aligned probing may overshoot the exact user-supplied max within a machine word, so callers must compare `> count`, not `== count+1` only.

## `sources/bpf-next/lib/sys_info.c`
- Purpose: parse, store, expose, and execute a bitmask-driven “dump system state” facility.
- Important symbols: `si_names[]`, `kernel_si_mask`, `sys_info_parse_param()`, sysctl handler pair, `sysctl_sys_info_handler()`, `__sys_info()`, and `sys_info()`.
- Dependencies/config: sysctl support under `CONFIG_SYSCTL`, bit helpers, string parsing via `strsep()`/`match_string()`, and dump facilities like `show_state()`, `show_mem()`, `ftrace_dump()`, and `trigger_all_cpu_backtrace()`.
- Integration role: lets kernel code or sysctl configuration choose bundles of debug dumps by name instead of wiring each callsite separately.
- Risks: `si_names` includes an empty string entry for `SYS_INFO_PANIC_CONSOLE_REPLAY`, so parse/readback intentionally omits it. Access to `kernel_si_mask` is unsynchronized and accepted as best-effort config state.
- Study notes: the user-facing ABI is the comma-separated names string; the execution path is just a bitmask-to-callback fanout.

## `sources/bpf-next/lib/syscall.c`
- Purpose: inspect another task’s current syscall state by sampling its saved registers while blocked.
- Important symbols: `collect_syscall()` and exported `task_current_syscall()`.
- Dependencies/config: task stack pinning (`try_get_task_stack`), architecture syscall helpers (`syscall_get_nr`, `syscall_get_arguments`, `user_stack_pointer`, `instruction_pointer`), and task inactivity synchronization.
- Integration role: debug/introspection helper for blocked tasks, likely used by procfs, tracing, or diagnostics.
- Risks: inherently race-prone; `task_current_syscall()` double-checks inactivity via `wait_task_inactive()` before and after sampling. If the target moves, caller gets `-EAGAIN`. `nr == -1` is the “not in syscall / exception path” marker.
- Study notes: current-task sampling is a fast special case; remote-task sampling is all about obtaining a stable blocked snapshot.

## `sources/bpf-next/lib/test-kstrtox.c`
- Purpose: module-based self-test for numeric string conversion helpers `kstrto*()`.
- Important symbols: macro test harness `TEST_OK` / `TEST_FAIL`, per-type test tables, and `test_kstrtox_init()` which runs all cases then returns `-EINVAL` so the module does not stay loaded.
- Dependencies/config: conversion APIs under test, `WARN()` for failures, module init/metadata.
- Integration role: regression coverage for parsing bases, signs, overflow, newline handling, and exact type bounds across signed/unsigned widths.
- Risks: not a KUnit test; failure reporting is warning-based and the module always aborts load. That makes it suitable for manual/CI diagnostics, not persistent runtime infrastructure.
- Study notes: the data tables are the main value. They document intended edge semantics very explicitly, especially newline acceptance and overflow rejection.

## `sources/bpf-next/lib/test_bitmap.c`
- Purpose: large module self-test suite for bitmap APIs, covering correctness, parsing/printing, iterators, read/write helpers, constant-evaluation expectations, and some microbenchmarks.
- Important symbols: `expect_eq_*` helpers, many `test_*()` functions, `KSTM_MODULE_LOADERS(test_bitmap)`, and global counters from `kselftest_module.h`.
- Dependencies/config: broad bitmap API surface, selftest module harness, parser/printer helpers, `ktime_get()` for performance measurements, and compile-time checks (`BUILD_BUG_ON`).
- Integration role: executable specification for bitmap semantics, including edge cases like `nbits == 0`, clump iteration, `bitmap_cut`, `bitmap_parse/list`, and `bitmap_read/write`.
- Risks: mixes correctness tests with performance logging and compile-time optimizer assumptions (`test_bitmap_const_eval()`), so failures may come from toolchain/config behavior as well as runtime bugs. Some tests assume 32/64-bit architectures explicitly.
- Study notes: this file is valuable as API documentation. The densest behavioral coverage is in parsing/printing tests and `bitmap_read/write` helper validation.

## `sources/bpf-next/lib/test_bitops.c`
- Purpose: small module self-test for basic bitops and count-order helpers, plus a benchmark-ish loop for `fns()`.
- Important symbols: enum-defined test bit positions, `g_bitmap`, `order_comb` tables, `test_fns()`, and `test_bitops_startup()`.
- Dependencies/config: bitops APIs (`set_bit`, `clear_bit`, `find_first_bit`, `get_count_order*`), random byte generation, timing with `ktime_get()`, and `CONFIG_64BIT` extra cases.
- Integration role: lightweight smoke test for a narrow bitops subset rather than full behavioral coverage.
- Risks: uses log/warn style validation instead of structured assertions; `test_fns()` assumes the target helper exists and is meaningful to benchmark in this config. The module stays loadable but does not expose pass/fail state beyond logs.
- Study notes: compared with `test_bitmap.c`, this is much narrower. The main useful content is the expected `get_count_order()` mapping table and the simple set/clear/find sanity check.
