## `sources/bpf-next/tools/testing/selftests/mm/ksm_tests.c`
- Purpose/integration: command-line KSM selftest covering merge, unmerge, zero-page behavior, NUMA cross-node policy, merge timing, hugepage-heavy timing, and COW break timing; it drives both `madvise(MADV_MERGEABLE)` and `prctl(PR_SET_MEMORY_MERGE)` modes while mutating `/sys/kernel/mm/ksm/*`.
- Key points: `struct ksm_sysfs`, `enum ksm_merge_type`, `ksm_merge_pages()`, `ksm_do_scan()`, `assert_ksm_pages_count()`, and the NUMA helpers are the core logic; dependencies are `kselftest.h`, `vm_util.h`, `thp_settings.h`, libnuma, `/proc/self/ksm_stat`, and KSM sysfs; risks/study notes: the repeated `|| ... ? 0 : ...` expressions in `ksm_save_def()`, `ksm_restore()`, and `main()` are precedence-sensitive and easy to misread, `allocate_memory()` checks `mmap()` against `NULL` instead of `MAP_FAILED`, several paths rely on GNU `void *` arithmetic, and the test globally rewrites KSM tunables so cleanup correctness matters.

## `sources/bpf-next/tools/testing/selftests/mm/madv_populate.c`
- Purpose/integration: validates `MADV_POPULATE_READ` and `MADV_POPULATE_WRITE` on anonymous private memory, including protection constraints, holes, actual population, and soft-dirty side effects.
- Key points: `sense_support()` gates the ABI, `range_is_populated()` / `range_is_softdirty()` inspect `/proc/self/pagemap` through `vm_util.h`, and the main path conditionally adds soft-dirty cases if `softdirty_supported()`; dependencies are `linux/mman.h`, `kselftest.h`, pagemap visibility, and vm helpers; risks/study notes: comment text in `test_softdirty()` says READ “should set softdirty” but the assertion expects the opposite, so the code is the authoritative behavior here.

## `sources/bpf-next/tools/testing/selftests/mm/map_fixed_noreplace.c`
- Purpose/integration: small regression test for `MAP_FIXED_NOREPLACE`, asserting expected failure on overlap and success on exact free adjacency.
- Key points: `find_base_addr()` reserves then unmaps a free span, and `main()` walks explicit overlap/containment/adjacency cases while reporting through kselftest; dependencies are basic `mmap`/`munmap` plus `/proc/$pid/maps` debug dumping; risks/study notes: the probe-and-reuse pattern assumes the chosen hole stays free until later mappings.

## `sources/bpf-next/tools/testing/selftests/mm/map_hugetlb.c`
- Purpose/integration: example-style selftest for anonymous `MAP_HUGETLB` mappings, optionally with a caller-selected hugepage order via `MAP_HUGE_SHIFT`.
- Key points: `default_huge_page_size()` chooses a default minimum size, `write_bytes()` / `read_bytes()` verify the mapping contents, and `argc` parsing allows overriding length and hugepage shift; dependencies are hugetlb pool availability, `vm_util.h`, and kselftest; risks/study notes: runtime success depends on preallocated hugepages and hugepage-aligned `munmap()`, and this source visibly relies on indirect headers for `errno`/`strerror()`.

## `sources/bpf-next/tools/testing/selftests/mm/map_populate.c`
- Purpose/integration: checks that `MAP_PRIVATE | MAP_POPULATE` pre-faults a file mapping without breaking private COW semantics when the parent later changes the shared backing page.
- Key points: `child_f()` remaps the tmpfile privately with `MAP_POPULATE`, `parent_f()` mutates the shared mapping after socket synchronization, and the child asserts it still sees the original `0xdeadbabe`; dependencies are tmpfile-backed file mappings, `socketpair()`, `fork()`, `msync()`, and kselftest; risks/study notes: pass/fail accounting is manually reconstructed across processes via `ksft_cnt`, so this file is as much a harness workaround as a VM test.

## `sources/bpf-next/tools/testing/selftests/mm/mdwe_test.c`
- Purpose/integration: harness-based ABI test for MDWE (`PR_SET_MDWE` / `PR_GET_MDWE`), covering invalid flag combinations, one-way flag transitions, inheritance across `fork()`, and executable map/mprotect restrictions.
- Key points: `FIXTURE_VARIANT(consecutive_prctl_flags)` models allowed/forbidden sequential flag updates, `FIXTURE_VARIANT(mdwe)` models enabled/forked/inherited states, and `arm64_BTI` checks that BTI permission changes remain allowed; dependencies are `linux/prctl.h`, `linux/mman.h`, `kselftest_harness.h`, and arm64 `HWCAP2_BTI` when relevant; risks/study notes: behavior is strongly kernel- and arch-specific, and the forked fixture exits the parent with the child status, so process structure is part of test control flow.

## `sources/bpf-next/tools/testing/selftests/mm/memfd_secret.c`
- Purpose/integration: validates the `memfd_secret` ABI by checking blocked file I/O, RLIMIT_MEMLOCK enforcement, blocked `vmsplice()`, and blocked remote access via `process_vm_readv()` and `ptrace()`.
- Key points: `memfd_secret()` wraps `__NR_memfd_secret`, `test_vmsplice()` exercises GUP-fast-sensitive access, and `test_remote_access()` forks a child accessor and treats blocked access or fatal signal as success; dependencies are libcap, `RLIMIT_MEMLOCK`, `vmsplice`, `ptrace`, `process_vm_readv`, and shared secret mappings; risks/study notes: the test changes capability/rlimit state up front, and its success criteria intentionally include child termination paths.

## `sources/bpf-next/tools/testing/selftests/mm/memory-failure.c`
- Purpose/integration: functional selftest for memory failure injection with `MADV_HWPOISON` and `MADV_SOFT_OFFLINE` on anonymous pages and shared file-backed page cache.
- Key points: fixture variants select hard vs soft injection, `prepare()` snapshots PFN and `HardwareCorrupted`, `check()` distinguishes SIGBUS cases from migration/replacement cases, and `cleanup()` calls `unpoison_memory()` then rechecks flags/accounting; dependencies are `vm_util.h` pagemap/kpageflags helpers, `kselftest_harness.h`, privileged poison support, and a non-tmpfs filesystem for page-cache cases; risks/study notes: this code assumes precise kernel-visible PFN flag transitions and SIGBUS metadata, so it is tightly coupled to low-level MM behavior.

## `sources/bpf-next/tools/testing/selftests/mm/merge.c`
- Purpose/integration: large regression suite for VMA merge logic, covering `mprotect`, `mremap`, fork/anon_vma interactions, KSM-enabled merges, uprobe interactions, and `mseal`-aware merges.
- Key points: `map_carveout()` creates a PROT_NONE sandbox for fixed mappings, `do_fork()` reopens the procmap query interface in children, and nearly every test validates final VMA boundaries with `find_vma_procmap()`; dependencies are `kselftest_harness.h`, `vm_util.h` procmap helpers, `prctl(PR_SET_MEMORY_MERGE)`, optional `__NR_mseal`, and perf uprobe sysfs type lookup; risks/study notes: many cases encode subtle anon_vma/vm_pgoff merge preconditions, and several tests depend on GNU pointer arithmetic plus environment support for niche MM features.

## `sources/bpf-next/tools/testing/selftests/mm/migration.c`
- Purpose/integration: stress-tests migration-entry code paths by moving pages back and forth across NUMA nodes while threads or child processes continuously read them.
- Key points: fixture setup discovers two NUMA nodes and spawns `nthreads - 1` workers, `migrate()` loops on `move_pages(..., MPOL_MF_MOVE_ALL)` for 20 seconds, and variants cover private/shared anon, THP, and hugetlb mappings; dependencies are libnuma, `numaif.h`, `thp_settings.h`, `prctl(PR_SET_PDEATHSIG)`, and long-running timing; risks/study notes: migration is treated as best-effort with retries, so failures can reflect environment pressure as much as MM bugs.

## `sources/bpf-next/tools/testing/selftests/mm/mkdirty.c`
- Purpose/integration: verifies that kernel operations which may mark PTEs/PMDs dirty do not accidentally make a read-only mapping writable.
- Key points: `do_test_write_sigsegv()` is the invariant checker, while individual cases trigger dirty-bit setting via `/proc/self/mem` writes, page migration with `mbind(MPOL_MF_MOVE)`, THP PTE splitting, and `UFFDIO_COPY`; dependencies are `vm_util.h` pagemap helpers, optional `userfaultfd`, THP detection via `read_pmd_pagesize()`, and signal handling; risks/study notes: feature availability is kernel-config dependent, and the test’s correctness hinges on catching a post-event `SIGSEGV` without altering the original byte.

## `sources/bpf-next/tools/testing/selftests/mm/mlock-random-test.c`
- Purpose/integration: randomized stress test for `mlock()` and `mlock2(MLOCK_ONFAULT)` under and above `RLIMIT_MEMLOCK`, with post-checks against `/proc/self/status` and `/proc/self/smaps`.
- Key points: `set_cap_limits()` clamps memlock rlimits and drops `CAP_IPC_LOCK`, `test_mlock_within_limit()` expects success on random subranges of a small chunk, and `test_mlock_outof_limit()` expects repeated failure without increasing `VmLck`; dependencies are libcap, `mlock2.h`, and procfs parsing; risks/study notes: randomness is time-seeded per test, so failures are not very reproducible, and the local `mlock2_()` helper correctness directly affects observed errno behavior.

## `sources/bpf-next/tools/testing/selftests/mm/mlock2-tests.c`
- Purpose/integration: targeted functional tests for `mlock2`, `mlockall`, `munlock`, `MLOCK_ONFAULT`, and VMA split/merge behavior visible in `/proc/self/maps` and `/proc/self/smaps`.
- Key points: `get_vm_area()` tracks VMA boundaries, `is_vmflag_set()` / `get_value_for_name()` parse smaps fields, and helpers like `lock_check()` / `is_vma_lock_on_fault()` distinguish fully locked vs lock-on-fault VMAs; dependencies are `mlock2.h`, procfs text layout, and standard mlock APIs; risks/study notes: these tests are parser-heavy and thus brittle to procfs formatting changes.

## `sources/bpf-next/tools/testing/selftests/mm/mlock2.h`
- Purpose/integration: shared helper header for the mlock selftests, providing a direct `mlock2_()` wrapper and a `seek_to_smaps_entry()` locator.
- Key points: integration is purely by inclusion from the two mlock test files; risks/study notes: `mlock2_()` is suspicious because `syscall()` already returns `-1` and sets `errno`, but this wrapper overwrites `errno` with `ret`, which would be `-1` on failure, and `seek_to_smaps_entry()` depends on permissive parsing of `/proc/self/smaps` lines.

## `sources/bpf-next/tools/testing/selftests/mm/mrelease_test.c`
- Purpose/integration: exercises `process_mrelease()` by creating a child that allocates and faults anonymous memory, then killing it and trying to reap its memory through a pidfd.
- Key points: `run_negative_tests()` checks invalid flags and the “live-but-not-dying” case, `alloc_noexit()` keeps the child alive until reparenting/kill, and the parent retries with doubling sizes on `ESRCH` to widen the reaping window; dependencies are `pidfd_open`, `process_mrelease`, `vm_util.h` page-size helper, and kill/wait synchronization; risks/study notes: this is intentionally race-sensitive and may grow the child allocation up to 1 GiB.

## `sources/bpf-next/tools/testing/selftests/mm/mremap_dontunmap.c`
- Purpose/integration: focused regression suite for `MREMAP_DONTUNMAP`, covering plain anonymous moves, shmem-backed moves, fixed-destination moves, and partial-range moves.
- Key points: `kernel_support_for_mremap_dontunmap()` probes ABI availability, `check_region_contains_byte()` validates moved vs emptied regions page-by-page, and the shmem case explicitly allows older kernels to reject the operation with `EINVAL`; dependencies are `mremap`, `memfd_create`, anonymous/shmem mmap semantics, and kselftest; risks/study notes: source-region verification assumes anonymous mappings become zero-backed after PTE migration, while shmem intentionally still exposes the moved data at the old virtual address.

## `sources/bpf-next/tools/testing/selftests/mm/mremap_test.c`
- Purpose/integration: broad correctness and performance suite for `mremap()`, including alignment rules, overlap rejection, VMA merge on expansion, partial in-range moves, multi-VMA moves/shrinks, userfaultfd-invalid multi-VMA cases, and 1 GiB optimization comparisons.
- Key points: `struct config` / `struct test` drive reusable scenarios, `get_source_mapping()` hunts fixed-alignment source VMAs above `mmap_min_addr`, and `remap_region()` uses threshold-based random-pattern validation to reduce validation cost on large mappings; dependencies are `/proc/self/maps`, `/proc/sys/vm/mmap_min_addr`, optional `userfaultfd`, and large virtual memory availability; risks/study notes: some cases map 1–2 GiB regions, fixed-address probing may interact with runtime layout/ASLR, and by default only a prefix of each moved region is validated unless `-t 0` is used.

## `sources/bpf-next/tools/testing/selftests/mm/mseal_helpers.h`
- Purpose/integration: utility header for mseal tests, bundling flat fail/skip/pass macros and fallback definitions for pkey-related constants and `u64`.
- Key points: it is a pure support file consumed by `mseal_test.c`; risks/study notes: low complexity, but it assumes kselftest macros are already available and encodes x86-style pkey bit packing semantics.

## `sources/bpf-next/tools/testing/selftests/mm/mseal_test.c`
- Purpose/integration: exhaustive syscall-level test matrix for `mseal()`, spanning VMA sealing, gaps, split/merge behavior, `mprotect`, `munmap`, `mremap`, `mmap(MAP_FIXED)`, discard-style `madvise`, pkeys, and address-0 edge cases.
- Key points: the file uses direct syscall wrappers (`sys_mseal`, `sys_mprotect`, `sys_mremap`, `sys_madvise`, pkey helpers), many paired `seal=false/true` behavioral comparisons, and `get_vma_size()` to verify post-operation VMA layout; dependencies are `__NR_mseal`, optional pkeys, memfd-backed mappings, `/proc/self/maps`, and kselftest; risks/study notes: this suite is highly ABI- and environment-sensitive, `test_seal_mprotect_two_vma_with_gap()` is invoked twice instead of as an obvious false/true pair, and `test_seal_zero_address()` assumes a successful mapping at address 0.

## `sources/bpf-next/tools/testing/selftests/mm/on-fault-limit.c`
- Purpose/integration: single regression test ensuring `mlockall(MCL_ONFAULT | MCL_FUTURE)` still respects `RLIMIT_MEMLOCK` when a later `MAP_POPULATE` mapping exceeds that limit.
- Key points: it reads the current memlock rlimit, enables on-fault locking, then expects a `MAP_POPULATE` anonymous mapping of `2 * rlim_max` to fail; dependencies are only mlock/mmap/rlimit and kselftest; risks/study notes: it skips root explicitly because elevated privilege can bypass the intended limit semantics.

## `sources/bpf-next/tools/testing/selftests/mm/page_frag/Makefile`
- Purpose/integration: minimal out-of-tree kbuild wrapper for building the `page_frag_test` kernel module from the selftests tree.
- Key points: `KDIR` defaults to the kernel root relative to the selftests directory or `$(O)`, `obj-m += page_frag_test.o`, and `all`/`clean` delegate to `make -C $(KDIR) M=$(PAGE_FRAG_TEST_DIR)`; risks/study notes: build behavior depends on the surrounding kernel tree layout rather than the usual user-space selftest harness.

## `sources/bpf-next/tools/testing/selftests/mm/page_frag/page_frag_test.c`
- Purpose/integration: kernel module that stress-tests page-fragment allocation/free behavior using a producer kthread, a consumer kthread, and a `ptr_ring`; the module’s `init` path runs the test and returns `-EAGAIN` after cleanup so it does not stay loaded.
- Key points: tunables are module params `nr_test`, `test_align`, `test_alloc_len`, `test_push_cpu`, and `test_pop_cpu`; core logic is `page_frag_push_thread()` using `page_frag_alloc[_align]`, `page_frag_pop_thread()` using `page_frag_free()`, and timeout/progress monitoring in `page_frag_test_init()`; dependencies are in-kernel APIs `page_frag_cache`, `ptr_ring`, `kthread_create_on_cpu`, and completions; risks/study notes: `test_pushed`, `test_popped`, and `force_exit` are shared without strong synchronization, so the test mixes allocator validation with concurrency assumptions.
