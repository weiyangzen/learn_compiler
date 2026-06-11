## `sources/bpf-next/lib/raid6/recov_ssse3.c`
- Purpose: x86 SSSE3-accelerated RAID-6 recovery backend for two failure modes: two missing data blocks (`raid6_2data_recov_ssse3`) and one missing data plus P parity (`raid6_datap_recov_ssse3`).
- Important symbols: `raid6_has_ssse3()` gates on `XMM`, `XMM2`, and `SSSE3`; `raid6_recov_ssse3` exports the backend with `.name = "ssse3x2"` on x86_64 or `"ssse3x1"` otherwise. Uses GF lookup tables `raid6_vgfmul`, `raid6_gfexi`, `raid6_gfinv`, `raid6_gfexp`.
- Dependencies/config: depends on `<linux/raid/pq.h>` and local `x86.h`; uses `raid6_call.gen_syndrome`, `raid6_get_zero_page()`, and `kernel_fpu_begin/end()`. `CONFIG_X86_64` selects 32-byte dual-lane paths vs 16-byte paths.
- Integration role: plugs into the RAID-6 recovery algorithm table; it reuses the generic syndrome generator to compute deltas, then finishes recovery with SSSE3 `pshufb` table lookups for GF multiplication.
- Risks: heavy inline asm with implicit register protocol and alignment assumptions (`movdqa`), so ABI/compiler constraints matter; pointer table is temporarily rewritten during recovery, so misuse outside expected call pattern would corrupt inputs.
- Study notes: `dp`/`dq` temporarily hold delta-P/delta-Q in the failed data buffers; the core trick is nibble-splitting bytes with `0x0f` masks and using shuffle tables to implement GF multiplies efficiently.

## `sources/bpf-next/lib/raid6/rvv.c`
- Purpose: RISC-V Vector (RVV) RAID-6 syndrome generation and XOR-syndrome update implementations, unrolled for 1/2/4/8 vector groups.
- Important symbols: `raid6_rvv{1,2,4,8}_gen_syndrome_real()` and `_xor_syndrome_real()`; final `RAID6_RVV_WRAPPER(1|2|4|8)` emits exported `struct raid6_calls` instances.
- Dependencies/config: includes `rvv.h`; explicitly errors if compiled with `__riscv_vector` enabled because the file manages vector ISA usage manually via inline asm `.option arch,+v`. Uses `vsetvli` to discover runtime vector length `vl`.
- Integration role: architecture-specific RAID-6 backend analogous to NEON/SSE families, with wrappers handling vector-context enter/exit and registration.
- Risks: loop increments assume `bytes` is compatible with `nsize * unroll`; correctness depends on vector state being disabled for the compiler but enabled inside asm blocks. Register allocation is manual across large asm blocks, especially in 8-way unrolls.
- Study notes: algorithm mirrors standard RAID-6 GF recurrence: P is XOR of data, Q is repeated multiply-by-2 in GF(2^8) plus XOR. The “left side optimization” in XOR paths updates Q without rereading old data blocks left of the modified window.

## `sources/bpf-next/lib/raid6/rvv.h`
- Purpose: shared RVV support header for kernel and userspace test builds.
- Important symbols: `rvv_has_vector()` runtime capability check; `RAID6_RVV_WRAPPER(_n)` macro that emits wrapper functions plus a `raid6_calls` descriptor named `raid6_rvvx##_n`.
- Dependencies/config: under `__KERNEL__` uses `<asm/vector.h>` for `kernel_vector_begin/end`; in userspace it stubs those and detects vector support with `getauxval(AT_HWCAP) & COMPAT_HWCAP_ISA_V`.
- Integration role: centralizes vector-context management and backend registration so `rvv.c` only defines the raw implementations.
- Risks: wrappers cast `size_t` to `unsigned long`, so the implementation assumes that width is sufficient on supported targets; userspace detection path is only as good as libc/auxv support.
- Study notes: exported backend names are `"rvvx1"`, `"rvvx2"`, `"rvvx4"`, `"rvvx8"`; priority is fixed at `0`, so selection ordering versus other backends is defined elsewhere.

## `sources/bpf-next/lib/raid6/sse1.c`
- Purpose: 32-bit x86 SSE1/MMXEXT RAID-6 syndrome generation backends, using MMX data ops plus SSE-era prefetch/nontemporal stores.
- Important symbols: `raid6_have_sse1_or_mmxext()`, `raid6_sse11_gen_syndrome()`, `raid6_sse12_gen_syndrome()`, exported as `raid6_sse1x1` and `raid6_sse1x2`.
- Dependencies/config: only built under `CONFIG_X86_32`; depends on `raid6_mmx_constants.x1d` from `raid6/mmx.c`, `<linux/raid/pq.h>`, and `x86.h`.
- Integration role: older x86 acceleration option for syndrome generation; `.xor_syndrome` is `NULL`, so it cannot service read-modify-write XOR updates.
- Risks: restricted to 32-bit builds; MMX/FPU state handling must stay correct; no XOR path means generic or other backends must cover partial updates.
- Study notes: implements GF multiply-by-2 via `pcmpgtb`/`paddb`/`pand`/`pxor`; `x1` and `x2` variants differ mainly by manual unrolling and wider streaming writes.

## `sources/bpf-next/lib/raid6/sse2.c`
- Purpose: SSE2 RAID-6 syndrome and XOR-syndrome implementations for x86, with x1/x2/x4 unrolled variants.
- Important symbols: `raid6_have_sse2()`, `raid6_sse21_*`, `raid6_sse22_*`, `raid6_sse24_*`; exported as `raid6_sse2x1`, `raid6_sse2x2`, and on x86_64 `raid6_sse2x4`.
- Dependencies/config: uses aligned constant table `raid6_sse_constants.x1d`; depends on `x86.h` and `<linux/raid/pq.h>`. `CONFIG_X86_64` enables the 4-way unroll.
- Integration role: more complete than SSE1 because it implements both full syndrome generation and incremental XOR updates.
- Risks: inline asm assumes 16-byte alignment and careful XMM register lifetimes; `movntdq` and `sfence` introduce cache/ordering behavior that must match intended streaming-write usage.
- Study notes: XOR paths use the standard RAID-6 optimization split into “right side” data walk plus “left side” Q-only update, avoiding full recomputation for modified ranges.

## `sources/bpf-next/lib/raid6/test/Makefile`
- Purpose: userspace build harness for RAID-6 library/test code across multiple SIMD backends.
- Important configuration: auto-detects `ARCH` from `uname -m`; conditionally sets `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_RISCV`, `CONFIG_LOONGARCH`, `CONFIG_ALTIVEC`, `CONFIG_KERNEL_MODE_NEON`, `CONFIG_RISCV_ISA_V`, and CPU feature defines for LSX/LASX.
- Dependencies: compiles copied source files from `..`, generated unrolled `.c` files via `unroll.awk`, and generated `tables.c` via `mktables`.
- Integration role: builds `raid6.a` and the `raid6test` executable, selecting architecture-specific objects much like the kernel Kbuild would.
- Risks: feature probing uses ad hoc compile tests and `rm ./-.o`; portability is limited and assumptions about toolchain names/options are hard-coded (`gcc`, `ld`, `ar`).
- Study notes: the copy rules (`%.c: ../%.c`) mean the test directory uses local snapshots of source files; generated unroll variants correspond directly to `.uc` templates.

## `sources/bpf-next/lib/raid6/test/test.c`
- Purpose: userspace regression test that exercises all available RAID-6 syndrome and recovery algorithms across failure combinations.
- Important symbols: `makedata()`, `test_disks()`, `main()`. Global aligned buffers `data`, `recovi`, `recovj`, and `dataptrs` simulate 16 disks including P/Q.
- Dependencies: `<linux/raid/pq.h>` provides `raid6_algos`, `raid6_recov_algos`, `raid6_call`, `raid6_dual_recov`, and `raid6_select_algo()`.
- Integration role: validates recovery backends against every syndrome generator, including incremental XOR update scenarios when `.xor_syndrome` exists.
- Risks: random data comes from libc `rand()` without seeding control; DQ recovery case is deliberately skipped as equivalent to RAID-5-style reconstruction plus recomputed Q.
- Study notes: test flow is “generate good P/Q, corrupt selected targets by redirecting pointers, recover, compare”; second phase simulates read-modify-write by toggling `xor_syndrome()` around regenerated data.

## `sources/bpf-next/lib/raid6/unroll.awk`
- Purpose: tiny code-generation filter for `.uc` templates used by RAID-6 backends/tests.
- Important behavior: lines containing `$$` are repeated `N` times with `$$ -> 0..N-1`; `$# -> N`; `$* -> $`.
- Dependencies/config: requires `-vN=n` on the awk command line.
- Integration role: generates manually unrolled C sources such as `int{1,2,4,...}.c`, `neon{1,2,4,8}.c`, `altivec*`, `vpermxor*`.
- Risks: purely textual substitution, so templates must be carefully authored to avoid accidental replacements or syntactic breakage.
- Study notes: this is the source of the repeated `$$` idiom seen in architecture templates; output stability depends entirely on template discipline.

## `sources/bpf-next/lib/raid6/x86.h`
- Purpose: shared x86/x86_64 RAID-6 support header for kernel and userspace test builds.
- Important symbols: userspace stubs for `kernel_fpu_begin/end`, `__aligned(x)`, CPUID feature bit constants, and `boot_cpu_has(int flag)`.
- Dependencies/config: active only on native x86 builds outside UML. Kernel path includes `<asm/fpu/api.h>`; userspace path implements feature probing with inline `cpuid`.
- Integration role: lets SIMD RAID-6 backends compile in both kernel and standalone test contexts with a common interface.
- Risks: userspace `boot_cpu_has()` is intentionally approximate and assumes modern CPUID semantics; feature-bit encoding is custom and tied to this helper.
- Study notes: flags with bit `0x100` use CPUID leaf 7 EBX; flags with bit `0x80` are read from ECX, otherwise EDX.

## `sources/bpf-next/lib/random32.c`
- Purpose: kernel pseudo-random generator implementation using the combined Tausworthe `lfsr113` algorithm, plus seeding and optional self-tests.
- Important symbols: `prandom_u32_state()`, `prandom_bytes_state()`, `prandom_seed_full_state()`, internal `prandom_warmup()`, and `CONFIG_RANDOM32_SELFTEST` test vectors.
- Dependencies: uses `struct rnd_state`, per-CPU state helpers, `get_random_bytes()`, `put_unaligned()`, `cond_resched()`, and initcall/selftest infrastructure.
- Integration role: provides fast deterministic pseudo-randomness APIs distinct from cryptographic RNGs.
- Risks: explicitly non-cryptographic; seeding must satisfy lower-bound constraints on `s1..s4`, enforced via `__seed`. Decoder-like selftest loops can be long but are gated by config.
- Study notes: `prandom_bytes_state()` fills full 32-bit chunks first, then spills leftover bytes from one more generated word; selftests verify boundary seeds and long-run sequence values against GSL.

## `sources/bpf-next/lib/ratelimit.c`
- Purpose: generic rate-limiting primitive implementing “at most `burst` events per `interval`”.
- Important symbols: `___ratelimit(struct ratelimit_state *rs, const char *func)`.
- Dependencies: `ratelimit_state` fields (`interval`, `burst`, `flags`, `rs_n_left`, `begin`, `lock`), `jiffies`, `raw_spin_trylock_irqsave`, `ratelimit_state_reset_miss()`, `ratelimit_state_inc_miss()`, and deferred printk.
- Integration role: shared kernel utility used by subsystems that want local ratelimit state instead of printk-global behavior.
- Risks: lockless fast-fail path may produce false positives around interval rollover by design; zero/negative configuration has special semantics and triggers warnings for likely uninitialized state.
- Study notes: if lock contention occurs, the function opportunistically decrements `rs_n_left` without resetting interval state; `RATELIMIT_MSG_ON_RELEASE` suppresses immediate “callbacks suppressed” emission.

## `sources/bpf-next/lib/rbtree.c`
- Purpose: core Linux red-black tree implementation, including augmented-tree hooks, iteration helpers, replacement, and postorder traversal.
- Important symbols: `rb_insert_color()`, `rb_erase()`, `__rb_insert()`, `____rb_erase_color()`, `rb_next()/rb_prev()`, `rb_replace_node[_rcu]()`, `rb_first_postorder()/rb_next_postorder()`, `rb_erase_linked()`.
- Dependencies: `<linux/rbtree_augmented.h>` for node macros, augmentation callbacks, and erase helper `__rb_erase_augmented()`.
- Integration role: foundational ordered-container primitive used widely across the kernel; this file supplies the balancing logic and exported traversal/update APIs.
- Risks: correctness depends on WRITE_ONCE discipline for child pointers to support lockless lookups; rotation/recolor code is dense and easy to misuse if callers violate insertion/linking preconditions.
- Study notes: insertion and deletion are structured around textbook cases, but optimized for inlining and optional augmentation; parent/color are packed into `__rb_parent_color`.

## `sources/bpf-next/lib/rbtree_test.c`
- Purpose: loadable kernel self-test/benchmark for normal, cached, and augmented red-black trees.
- Important symbols: `struct test_node`, insertion/erase helpers, `RB_DECLARE_CALLBACKS_MAX(...)` for augmentation, `check()`/`check_augmented()`, `basic_check()`, `augmented_check()`, `rbtree_test_init()`.
- Dependencies: `prandom_u32_state()`, module params (`nnodes`, `perf_loops`, `check_loops`, `seed`), cycle counter `get_cycles()`, kmalloc helpers, rbtree APIs.
- Integration role: validates ordering, coloring, black-height properties, postorder traversal, cached-root helpers, and augmentation propagation under randomized workloads.
- Risks: test deliberately returns `-EAGAIN` from init to auto-unload; duplicate keys are allowed and always inserted to the right, so ordering check only enforces nondecreasing keys.
- Study notes: augmentation stores subtree max of `val`; verification recomputes subtree maxima from children to ensure callbacks stay consistent across updates.

## `sources/bpf-next/lib/rcuref.c`
- Purpose: slowpath logic for `rcuref`, a scalable reference-count scheme for RCU-managed objects.
- Important symbols: `rcuref_get_slowpath()` and `rcuref_put_slowpath()`.
- Dependencies: `rcuref_t`, atomic ops, `RCUREF_*` zone constants (`MAXREF`, `SATURATED`, `RELEASED`, `DEAD`, `NOREF`), `WARN_ONCE`, and `smp_acquire__after_ctrl_dep()`.
- Integration role: complements fast-path inline ops in headers by handling dead-zone, no-ref, and saturation cases safely under races.
- Risks: semantics are subtle: dead/saturated zones intentionally absorb unconditional increments/decrements. Misunderstanding the RCU lifetime contract can still create UAF outside the counter’s guarantees.
- Study notes: successful last put is the `NOREF -> DEAD` cmpxchg; failed cmpxchg means a concurrent get/put won the race and the caller must not destroy the object.

## `sources/bpf-next/lib/reed_solomon/Makefile`
- Purpose: Kbuild fragment for the generic Reed-Solomon library and its test module.
- Important configuration: `obj-$(CONFIG_REED_SOLOMON) += reed_solomon.o`; `obj-$(CONFIG_REED_SOLOMON_TEST) += test_rslib.o`.
- Integration role: exposes the library as a configurable kernel object and the test as a separate optional module.
- Risks: none in-file beyond standard Kbuild gating.
- Study notes: encoder/decoder support variants inside `reed_solomon.c` are further controlled by `CONFIG_REED_SOLOMON_ENC8/DEC8/ENC16/DEC16`.

## `sources/bpf-next/lib/reed_solomon/decode_rs.c`
- Purpose: generic included-body implementation of Reed-Solomon decoding and correction, shared by 8-bit and 16-bit wrappers.
- Important symbols/steps: syndrome formation, optional caller-provided syndrome fast path, erasure locator initialization, Berlekamp-Massey (`lambda`, `b`, `t`), Chien search (`root`, `loc`), evaluator polynomial `omega`, Forney-style magnitude calculation, and syndrome recheck.
- Dependencies: expects surrounding wrapper locals such as `rsc`, `data`, `par`, `len`, `s`, `no_eras`, `eras_pos`, `invmsk`, `corr`; uses codec tables `alpha_to/index_of`, `rs_modnn()`, and decoder workspace buffers in `rsc->buffers`.
- Integration role: core decoder engine included into `decode_rs8()` and `decode_rs16()`.
- Risks: wrapper-level serialization is required because buffers live in `rs_control`; multiple early `-EBADMSG` exits represent distinct uncorrectable conditions, including impossible locations and syndrome mismatch after computed correction.
- Study notes: if `corr && eras_pos` are provided, the function emits a correction pattern instead of mutating the codeword in place; otherwise it patches `data`/`par` directly.

## `sources/bpf-next/lib/reed_solomon/encode_rs.c`
- Purpose: generic included-body Reed-Solomon parity generator shared by 8-bit and 16-bit wrappers.
- Important symbols/logic: computes feedback term `fb` from input symbol XOR leading parity, updates parity shift register using `genpoly`, then shifts `par[]`.
- Dependencies: relies on wrapper-supplied locals (`rsc`, `data`, `len`, `par`, `invmsk`), codec tables `index_of`, `alpha_to`, `genpoly`, and `rs_modnn()`.
- Integration role: core encoder engine included into `encode_rs8()` and `encode_rs16()`.
- Risks: caller must zero-init `par[]` before use; invalid `len` relative to code parameters returns `-ERANGE`.
- Study notes: parity buffer is updated in place and stored as `uint16_t` symbols even for 8-bit payload APIs so larger symbol sizes remain representable.

## `sources/bpf-next/lib/reed_solomon/reed_solomon.c`
- Purpose: runtime-configurable generic Reed-Solomon library: codec construction/caching, control allocation, and typed encode/decode wrappers.
- Important symbols: `codec_init()`, `free_rs()`, `init_rs_internal()`, `init_rs_gfp()`, `init_rs_non_canonical()`, and wrapper exports `encode_rs8/16`, `decode_rs8/16`.
- Dependencies/config: uses global `codec_list` protected by `rslistlock`; builds GF tables from either `gfpoly` or `gffunc`; includes `encode_rs.c` / `decode_rs.c` into wrapper functions gated by config macros.
- Integration role: central ownership layer for RS codecs so multiple users can share immutable lookup tables while keeping per-instance decode buffers in `rs_control`.
- Risks: `rs_control` decode buffers are not concurrency-safe for parallel decoding on one instance; codec construction can be expensive and is intended for init-time use, not hot paths.
- Study notes: `codec_init()` verifies primitiveness by checking the field sequence cycles back to `alpha_to[0]`; generator polynomial is stored in index form for faster encoding.

## `sources/bpf-next/lib/reed_solomon/test_rslib.c`
- Purpose: kernel test module for the generic Reed-Solomon library across many code parameter sets, padding cases, and decoder interfaces.
- Important symbols: parameter tables `Tab[]`, workspace allocator `alloc_ws()`, random codeword/error generator `get_rcw_we()`, syndrome calculator `compute_syndrome()`, `exercise_rs()` and `exercise_rs_bc()`.
- Dependencies: RS API (`init_rs`, `encode_rs16`, `decode_rs16`, `free_rs`), kernel random helpers, module params `v`, `ewsc`, `bc`.
- Integration role: validates three decode modes: correction-buffer, caller-supplied syndrome, and in-place mutation; optionally probes behavior beyond correction capacity for silent failures.
- Risks: many randomized trials can be expensive; beyond-capacity checks only flag silent decode-to-noncodeword cases, not all semantic miscorrections.
- Study notes: erasures may optionally leave the symbol intact (`ewsc`), which tests the decoder’s handling of location hints separately from corruption.

## `sources/bpf-next/lib/ref_tracker.c`
- Purpose: debug-oriented reference tracking facility that records allocation/free stack traces per tracked reference and can report leaks or double-frees.
- Important symbols: `ref_tracker_alloc()`, `ref_tracker_free()`, `ref_tracker_dir_exit()`, `ref_tracker_dir_print[_locked|_snprint]()`, internal `struct ref_tracker`, `struct ref_tracker_dir_stats`, and debugfs helpers when `CONFIG_DEBUG_FS`.
- Dependencies: stack depot/stack trace APIs, list management, refcounts in `ref_tracker_dir`, optional debugfs/xarray/workqueue infrastructure.
- Integration role: subsystems embed/use `ref_tracker_dir` to audit object lifetime discipline and surface outstanding references with stack aggregation.
- Risks: best-effort tracking can degrade to `untracked`/`no_tracker` counters on allocation failure; debugfs teardown is asynchronous and carefully synchronized, so misuse of dir lifetime outside this protocol is dangerous.
- Study notes: freed trackers go to a quarantine list with bounded retention so later double-free reports can show both alloc and free stacks; leak reports aggregate by allocation stack to keep output compact.

## `sources/bpf-next/lib/refcount.c`
- Purpose: out-of-line helpers for hardened `refcount_t` operations not implemented purely inline.
- Important symbols: `refcount_warn_saturate()`, `refcount_dec_if_one()`, `refcount_dec_not_one()`, `refcount_dec_and_mutex_lock()`, `refcount_dec_and_lock()`, `refcount_dec_and_lock_irqsave()`.
- Dependencies: `refcount_t`, atomic cmpxchg helpers, mutex/spinlock primitives, `REFCOUNT_SATURATED`, `WARN_ONCE`.
- Integration role: provides safe higher-level decrement patterns and centralized warning behavior for overflow/underflow/use-after-free indications.
- Risks: saturation intentionally leaks instead of wrapping; callers must understand that some helpers return success while leaving the counter saturated to avoid worse corruption.
- Study notes: `refcount_dec_not_one()` is the key predicate used by the lock-taking helpers to cheaply reject the common “not last ref” case before acquiring a lock.

## `sources/bpf-next/lib/rhashtable.c`
- Purpose: concurrent, resizable hash table core with RCU-friendly lookups, per-bucket locking, deferred resizing, nested bucket-table fallback, and iterator support.
- Important symbols: allocation helpers (`bucket_table_alloc`, `nested_bucket_table_alloc`), rehash machinery (`rhashtable_rehash_*`), insertion path (`rhashtable_try_insert`, `rhashtable_insert_slow`), walkers (`rhashtable_walk_*`), init/destroy APIs, and nested bucket accessors.
- Dependencies: substantial kernel infra: RCU, workqueues, irq_work, jhash/random, lockdep, vmalloc/kvalloc, `rhashtable_params`, `rht_*` macros/helpers from headers.
- Integration role: general-purpose scalable hash table for kernel subsystems needing concurrent mutation and lookup with amortized resizing.
- Risks: algorithm is subtle: lookups may miss entries during concurrent resize but must never loop forever; insertion may trigger async rehash and nested tables complicate bucket access/locking. Correct caller key/hash/compare setup is essential.
- Study notes: resize policy grows above 75% load and can shrink below 30% when enabled; iterator API is resize-aware and reports `-EAGAIN` so callers can restart. Nested tables are used as a fallback when large contiguous bucket arrays cannot be allocated atomically.

## `sources/bpf-next/lib/sbitmap.c`
- Purpose: scalable bitmap and bitmap-queue allocator with per-CPU allocation hints, deferred clears, shallow allocation limits, and waiter wake batching.
- Important symbols: `sbitmap_init_node()`, `sbitmap_get()`, `sbitmap_any_bit_set()`, `sbitmap_weight()`, `sbitmap_queue_init_node()`, `__sbitmap_queue_get[_batch]()`, `sbitmap_queue_clear[_batch]()`, wake/wait helpers.
- Dependencies: per-CPU storage, atomic/bit operations, wait queues, seq_file, `get_random_u32_below()`, and sbitmap header macros like `SB_NR_TO_INDEX`.
- Integration role: core allocation primitive used by queue/tag allocators where low-contention bit allocation and bounded wakeups matter.
- Risks: correctness relies on memory-ordering comments around clear/get/wakeup paths; deferred-clear batching means the visible free-state can lag until swap occurs. Round-robin and shallow-depth modes change hint semantics.
- Study notes: deferred clears are stored in `map->cleared` and merged back lazily; `sbitmap_queue` layers wake batching and wait queues over the raw bitmap, with `wake_batch` derived from depth and shallow limits.
