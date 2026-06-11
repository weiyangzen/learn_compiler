## `sources/bpf-next/tools/testing/selftests/mm/guard-regions.c`
- Purpose: exhaustive kselftest coverage for `MADV_GUARD_INSTALL` / `MADV_GUARD_REMOVE` across anonymous, shmem, and local file-backed VMAs.
- Important symbols/config: `enum backing_type`; fixture variants `anon`/`shmem`/`file`; `mmap_()` centralizes backing-specific `mmap()` flags; signal-based probes `try_read_buf()` / `try_write_buf()` / `try_read_write_buf()` detect SIGSEGV without crashing; helpers for pagemap/procmap/pattern setup validate data preservation and VMA metadata.
- Dependencies: `kselftest_harness.h`, `vm_util.h`, `thp_settings.h`, `../pidfd/pidfd.h`, Linux UAPI for `userfaultfd`, `process_madvise`, pagemap scan, THP, memfd, seals.
- Integration role: validates MM guard-region semantics against `madvise`, `munmap`, `mprotect`, `mremap`, `fork`, `MADV_*` reclaim/populate hints, `userfaultfd`, pagemap flags, THP collapse rejection, and file-backed corner cases.
- Risks: heavy dependence on kernel config, privileges, filesystem behavior, THP availability, `userfaultfd`/`process_madvise` permissions; signal-jump probing is intentionally nontrivial and can hide subtle control-flow issues; some tests are explicitly skipped when local filesystem VMA merging is not “sane”.
- Study notes: key behavioral expectations are “guards survive non-destructive operations”, “unmap/remap clears guards”, “guards are per-mapping even for `MAP_PRIVATE`”, and “observable through `/proc/self/pagemap` and `PAGEMAP_SCAN`”.

## `sources/bpf-next/tools/testing/selftests/mm/gup_longterm.c`
- Purpose: matrix test for long-term GUP/FOLL_PIN behavior on file-backed mappings, especially whether writable long-term pins are permitted on specific filesystems.
- Important symbols/config: `enum test_type` distinguishes RO/RW, fast/non-fast, and optional io_uring buffer registration; `do_test()` is the core decision engine; `fs_is_unknown()` and `fs_supports_writable_longterm_pinning()` encode expected filesystem policy; `test_cases[]` expands scenarios over `MAP_SHARED`/`MAP_PRIVATE`.
- Dependencies: `local_config.h` gates `liburing`; kernel UAPI `mm/gup_test.h`; `vm_util.h` for hugepage-size discovery; `memfd_create`, `tmpfile`, `mkstemp`, hugetlb memfd.
- Integration role: drives `/sys/kernel/debug/gup_test` ioctl `PIN_LONGTERM_TEST_START/STOP` and, optionally, `io_uring_register_buffers()` as two user-visible entry points into long-term pinning.
- Risks: behavior is filesystem-sensitive and intentionally treats “unknown fs” as skip for shared writable tests; hugetlb coverage can skip for lack of huge pages; there is a typo in one message (`(EINVAL)n`) but not logic-critical.
- Study notes: the core policy encoded here is “RO pins and private mappings should work; shared writable long-term pins should only work on special filesystems like tmpfs/hugetlbfs”.

## `sources/bpf-next/tools/testing/selftests/mm/gup_test.c`
- Purpose: user-space driver for the kernel `gup_test` debugfs interface, covering benchmarks and basic tests for GUP, FOLL_PIN, long-term pinning, and page dumping.
- Important symbols/config: global `cmd`, `size`, `repeats`, thread count, and `FOLL_WRITE`; `gup_thread()` performs ioctl loops and prints timing or completion; getopt flags choose command (`-u`, `-a`, `-L`, `-U`, `-b`, `-c`), mapping mode, THP hinting, file source, and per-call page count.
- Dependencies: `mm/gup_test.h`, `kselftest.h`, `vm_util.h`, pthreads, debugfs file `/sys/kernel/debug/gup_test`.
- Integration role: a standalone exerciser/benchmark for kernel GUP test hooks, including multi-threaded invocation against one mapped region.
- Risks: assumes root/debugfs availability; shared `struct gup_test gup` is copied per thread so command arguments are stable, but global `cmd/size/repeats` mean one-process/one-mode execution only; opens target file with `O_RDWR|O_CREAT`, so test side effects depend on `-f`.
- Study notes: useful for understanding userspace contract of `struct gup_test`, especially `nr_pages_per_call`, `gup_flags`, `which_pages[]`, and the benchmark/basic ioctl split.

## `sources/bpf-next/tools/testing/selftests/mm/hmm-tests.c`
- Purpose: broad selftest harness for HMM/device-mirror behavior: device reads/writes, migration to/from device-private or device-coherent memory, snapshots, exclusivity, CoW, fork, huge pages, and benchmarks.
- Important symbols/config: fixtures `hmm` and `hmm2` select one or two emulated devices; `struct hmm_buffer` packages source mapping, mirror buffer, size, stats; `hmm_dmirror_cmd()` wraps the private test-module ioctl ABI and records `cpages`/`faults`; many tests toggle THP, hugetlb, protection, fork, mremap, partial unmap, and failure injection flags.
- Dependencies: `lib/test_hmm_uapi.h` private UAPI, `mm/gup_test.h`, `mm/vm_util.h`, kselftest harness, `/dev/hmm_dmirror*` test devices, optional THP/hugetlb support, debugfs `gup_test`.
- Integration role: this is effectively the user-space ABI conformance suite for the HMM test driver, checking both migration correctness and page-table/snapshot semantics seen by devices.
- Risks: tightly coupled to the test kernel module and specialized configs; many tests depend on timing, page size alignment, THP availability, or signal/process behavior; benchmark path mixes correctness and performance reporting.
- Study notes: the most important helpers are `hmm_migrate_sys_to_dev()`, `hmm_migrate_dev_to_sys()`, snapshot tests, and `hmm_gup_test`, which connects HMM residency with GUP/pinning behavior.

## `sources/bpf-next/tools/testing/selftests/mm/hugepage-mmap.c`
- Purpose: minimal hugetlb memfd smoke test: map 256 MiB, write byte pattern, read it back.
- Important symbols/config: fixed `LENGTH` 256 MiB; `memfd_create(..., MFD_HUGETLB)` requests hugetlb backing; `write_bytes()` and `read_bytes()` verify contents.
- Dependencies: `kselftest.h`, `mmap`, `memfd_create`, hugetlb availability.
- Integration role: basic functional coverage for hugetlb-backed `mmap()` via memfd instead of path-based hugetlbfs.
- Risks: no `ftruncate()`, so behavior relies on hugetlb memfd/mapping semantics; large fixed allocation can fail on small test systems.
- Study notes: this is intentionally simple and mostly useful as a sanity baseline.

## `sources/bpf-next/tools/testing/selftests/mm/hugepage-mremap.c`
- Purpose: exercise `mremap()` on hugetlb mappings, including move-to-fixed-address and negative behavior after unmap, with extra `userfaultfd` registration in the scenario.
- Important symbols/config: variable length in MiB, default 10 MiB; source mappings `haddr`/`daddr` are hugetlb shared memfd mappings meant to encourage PMD sharing, destination `vaddr` is anonymous shared; `register_region_with_uffd()` sets up UFFD and registers a separate anonymous mapping.
- Dependencies: `kselftest.h`, `vm_util.h`, `userfaultfd` UAPI, memfd hugetlb.
- Integration role: covers hugetlb `mremap()` move behavior and a failure case after unmapping.
- Risks: `register_region_with_uffd(haddr, length)` ignores caller-provided `haddr` and remaps a fresh anonymous range locally, so it is not actually registering the hugetlb region; suggested fixed virtual addresses are heuristic and may not map as requested on all systems.
- Study notes: the real test path is `mremap(haddr -> vaddr)` followed by data verification; the UFFD helper looks more like collateral setup than direct validation of the moved mapping.

## `sources/bpf-next/tools/testing/selftests/mm/hugepage-shm.c`
- Purpose: classic SysV shared-memory hugepage sample/test using `SHM_HUGETLB`.
- Important symbols/config: fixed `LENGTH` 256 MiB; `shmget(..., SHM_HUGETLB | IPC_CREAT | SHM_R | SHM_W)` allocates; `shmat`, full write loop, full readback loop, then `shmdt` and `IPC_RMID`.
- Dependencies: SysV IPC/shm APIs and hugetlb support.
- Integration role: basic coverage for hugepage-backed SysV shared memory rather than `mmap`/memfd paths.
- Risks: standalone exit-code style, not kselftest-formatted; uses fixed key `2`, which can collide with preexisting segments.
- Study notes: mostly demonstrates that hugepage semantics also apply through the SysV shm API surface.

## `sources/bpf-next/tools/testing/selftests/mm/hugepage-vmemmap.c`
- Purpose: verify hugetlb vmemmap optimization/page-flag layout by inspecting pagemap PFN and `/proc/kpageflags`.
- Important symbols/config: flag expectations `HEAD_PAGE_FLAGS` and `TAIL_PAGE_FLAGS`; `virt_to_pfn()` reads `/proc/self/pagemap`; `check_page_flags()` verifies first PFN is compound head+huge and the rest are compound tail+huge, explicitly checking fake `page_head` handling when `hugetlb_free_vmemmap` is enabled.
- Dependencies: `vm_util.h`, `/proc/self/pagemap`, `/proc/kpageflags`, hugetlb allocation.
- Integration role: ABI-adjacent validation that kernel page metadata for huge pages is exported consistently to user space.
- Risks: requires privileged PFN visibility on some kernels; direct `read()`/`lseek()` calls have minimal error handling.
- Study notes: this file is primarily about metadata correctness, not functional data access.

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb-madvise.c`
- Purpose: functional coverage for `MADV_DONTNEED` and `MADV_REMOVE` on hugetlb anonymous and file-backed mappings, with accounting against free huge pages.
- Important symbols/config: `validate_free_pages()` macro checks global hugetlb pool deltas; `write_fault_pages()` / `read_fault_pages()` force population; tests cover invalid ranges, alignment rules, anonymous/private/shared hugetlb mappings, and hole-punch interactions.
- Dependencies: `vm_util.h` for hugepage size and free-page accounting; `kselftest.h`; memfd hugetlb; `fallocate`.
- Integration role: validates hugetlb-specific reclaim/removal behavior and documents current quirks where private pages may also be freed by hole punch / `MADV_REMOVE`.
- Risks: assumes a stable global free hugepage count and enough reserve; several expectations intentionally codify historical-but-“not correct” behavior.
- Study notes: the most valuable part is the distinction between private vs shared hugetlb file mappings and how accounting changes after reads, writes, `MADV_DONTNEED`, and hole punch.

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb-read-hwpoison.c`
- Purpose: regression tests for reading hugetlb file mappings normally and after `MADV_HWPOISON`, including seek-then-read behavior.
- Important symbols/config: chunked file initialization via `setup_filemap()`; validators `read_hugepage_filemap()` and `seek_read_hugepage_filemap()` check how much data remains readable after poisoning a base page inside a hugepage.
- Dependencies: hugetlb memfd (`MFD_HUGETLB`), `fstatfs()` against `HUGETLBFS_MAGIC`, `madvise(..., MADV_HWPOISON)`.
- Integration role: checks user-visible read semantics for hwpoisoned hugetlb-backed files.
- Risks: `MADV_HWPOISON` needs privilege/support; expectations are sensitive to hugepage layout assumptions described in comments.
- Study notes: the test is really about file `read()` truncation/termination behavior when one subpage inside a huge folio is poisoned.

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb-soft-offline.c`
- Purpose: verify `MADV_SOFT_OFFLINE` behavior on hugetlb pages when `/proc/sys/vm/enable_soft_offline` is enabled vs disabled.
- Important symbols/config: `do_soft_offline()` allocates and soft-offlines a base page inside a hugepage mapping; `set_enable_soft_offline()` and `read_nr_hugepages()` use shell `popen()` to manipulate/read sysctls and hugetlb counts; expected errno is `0` or `EOPNOTSUPP`.
- Dependencies: `kselftest.h`, hugetlb memfd, `/proc/sys/vm/enable_soft_offline`, `/sys/kernel/mm/hugepages/.../nr_hugepages`.
- Integration role: connects hugetlb page health/offline policy with observable hugepage pool accounting.
- Risks: modifies global system knobs; uses shell commands instead of direct file I/O; tests are disruptive and require suitable permissions/environment.
- Study notes: the key assertion is not only syscall return behavior but pool-size decrement when soft-offlining is enabled.

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb_dio.c`
- Purpose: regression test for hugetlb page leaks after O_DIRECT writes that pin a hugetlb user buffer.
- Important symbols/config: `get_dio_alignment()` queries `statx(STATX_DIOALIGN)`; `check_dio_alignment()` skips parameter combinations that would fail before reaching pin/unpin logic; `run_dio_using_hugetlb()` compares free hugepage count before allocation and after `munmap()`.
- Dependencies: `vm_util.h`, `kselftest.h`, `statx`, `O_DIRECT`, hugetlb anonymous mapping, tmpfile-on-`/tmp`.
- Integration role: validates that direct-I/O paths correctly unpin hugetlb-backed user buffers for aligned and offset variants.
- Risks: depends on filesystem DIO support and reported alignment; global free-hugepage accounting can be noisy if the system is busy.
- Study notes: this test is specifically about post-I/O unpin/leak detection, not data correctness.

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb_fault_after_madv.c`
- Purpose: race test for SIGBUS after repeated `MADV_DONTNEED` against a concurrently touched hugetlb page.
- Important symbols/config: one hugetlb page only; `touch()` writes the first byte in a loop while `madv()` repeatedly issues `MADV_DONTNEED`; SIGBUS handler uses `sigsetjmp`/`siglongjmp` to record failure.
- Dependencies: `vm_util.h`, `kselftest.h`, pthreads, hugetlb pool constrained to exactly one page.
- Integration role: concurrency regression reproducer for hugetlb fault-vs-madv interactions.
- Risks: intentionally racy and environment-sensitive; only meaningful when exactly one huge page is available.
- Study notes: the test outcome is “no SIGBUS across many race attempts”, not detailed state inspection.

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb_madv_vs_map.c`
- Purpose: race test ensuring `MADV_DONTNEED` on the sole hugepage does not allow a competing thread to allocate another hugepage spuriously.
- Important symbols/config: three threads perform `madvise`, touch, and extra `mmap(MAP_HUGETLB)` attempts; test loops several times and fails if the extra allocation succeeds.
- Dependencies: `vm_util.h`, `kselftest.h`, pthreads, exactly one free hugepage required.
- Integration role: regression coverage for hugetlb reservation/accounting races between discard and concurrent allocation.
- Risks: intentionally race-dependent; returns `KSFT_PASS/FAIL` directly without full kselftest header/plan framing.
- Study notes: this is a narrow allocator-accounting bug detector, not a general hugetlb functional test.

## `sources/bpf-next/tools/testing/selftests/mm/hugetlb_reparenting_test.sh`
- Purpose: shell-driven cgroup hugetlb reparenting/accounting test for cgroup v1 and optional v2.
- Important symbols/config: root-only; manipulates `nr_hugepages`, mounts cgroup and hugetlbfs if needed, writes hugetlbfs files via companion `write_to_hugetlbfs`, and checks `memory.*` plus `hugetlb.*` usage with retries/tolerance.
- Dependencies: cgroup mount layout, hugetlbfs, `/proc/sys/vm/nr_hugepages`, external test binary `write_to_hugetlbfs`.
- Integration role: validates hugetlb charges on parent/child cgroups, reparenting after `rmdir`, and uncharge after file removal.
- Risks: globally mutates hugetlb pool and cgroup hierarchy; cleanup is best-effort; tolerance-based assertions accept approximate values rather than exact byte accounting.
- Study notes: `ksft_skip=4` follows kselftest shell convention; notable scenarios are “charge/rmdir/uncharge”, “parent + child usage”, and “child-only usage”.

## `sources/bpf-next/tools/testing/selftests/mm/khugepaged.c`
- Purpose: large THP/khugepaged selftest suite covering khugepaged collapse and `MADV_COLLAPSE` for anonymous, file, and shmem memory with many corner cases.
- Important symbols/config: `struct mem_ops` abstracts anon/file/shmem setup, faulting, cleanup, and hugepage checks; `struct collapse_context` abstracts khugepaged vs direct madvise collapse; extensive helpers manage THP settings, file backing, readahead suppression, swap checks, and validation of preserved contents.
- Dependencies: `vm_util.h`, `thp_settings.h`, `/sys/kernel/mm/transparent_hugepage/*`, `/proc/self/smaps`, optional tmpfs/read-only-file THP support, `memfd_create`, `MADV_COLLAPSE`.
- Integration role: central MM selftest for collapse policy, scan thresholds (`max_ptes_none/swap/shared`), fork/CoW behavior, compound-page splits, swap-in, existing THPs, and page-cache-installed huge PMDs.
- Risks: very environment-sensitive; mutates many global THP/khugepaged settings and relies on cleanup; some tests only make sense when kernel config/features such as file THP or `MADV_COLLAPSE` exist.
- Study notes: understand `mem_ops` + `collapse_context` first; then the suite decomposes into “what pages exist in the PTE table” and “which collapse engine is being exercised”.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_compaction.sh`
- Purpose: thin wrapper invoking `./run_vmtests.sh -t compaction`.
- Important symbols/config: `set -e` and single delegated test selector.
- Dependencies: external `run_vmtests.sh`.
- Integration role: kselftest category launcher.
- Risks: none in-script beyond delegated runner behavior.
- Study notes: same pattern repeats across the `ksft_*.sh` wrappers.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_cow.sh`
- Purpose: wrapper for `./run_vmtests.sh -t cow`.
- Important symbols/config: no local logic beyond `set -e`.
- Dependencies: `run_vmtests.sh`.
- Integration role: groups copy-on-write MM tests.
- Risks: delegated entirely to runner.
- Study notes: category-only entrypoint.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_gup_test.sh`
- Purpose: wrapper for `./run_vmtests.sh -t gup_test`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: groups GUP-related tests.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_hmm.sh`
- Purpose: wrapper for `./run_vmtests.sh -t hmm`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: HMM test suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_hugetlb.sh`
- Purpose: wrapper for `./run_vmtests.sh -t hugetlb`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: hugetlb suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_hugevm.sh`
- Purpose: wrapper for `./run_vmtests.sh -t hugevm`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: huge VM-related suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_ksm.sh`
- Purpose: wrapper for `./run_vmtests.sh -t ksm`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: KSM suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_ksm_numa.sh`
- Purpose: wrapper for `./run_vmtests.sh -t ksm_numa`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: NUMA-focused KSM suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_madv_guard.sh`
- Purpose: wrapper for `./run_vmtests.sh -t madv_guard`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: guard-region suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_madv_populate.sh`
- Purpose: wrapper for `./run_vmtests.sh -t madv_populate`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: `MADV_POPULATE_*` suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_mdwe.sh`
- Purpose: wrapper for `./run_vmtests.sh -t mdwe`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: MDWE suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_memfd_secret.sh`
- Purpose: wrapper for `./run_vmtests.sh -t memfd_secret`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: memfd-secret suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_memory_failure.sh`
- Purpose: wrapper for `./run_vmtests.sh -t memory-failure`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: memory-failure suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_migration.sh`
- Purpose: wrapper for `./run_vmtests.sh -t migration`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: migration suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_mkdirty.sh`
- Purpose: wrapper for `./run_vmtests.sh -t mkdirty`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: dirty-page tracking suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_mlock.sh`
- Purpose: wrapper for `./run_vmtests.sh -t mlock`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: `mlock` suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_mmap.sh`
- Purpose: wrapper for `./run_vmtests.sh -t mmap`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: `mmap` suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_mremap.sh`
- Purpose: wrapper for `./run_vmtests.sh -t mremap`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: `mremap` suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_page_frag.sh`
- Purpose: wrapper for `./run_vmtests.sh -t page_frag`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: page-fragmentation suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_pagemap.sh`
- Purpose: wrapper for `./run_vmtests.sh -t pagemap`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: pagemap suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_pfnmap.sh`
- Purpose: wrapper for `./run_vmtests.sh -t pfnmap`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: PFNMAP suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_pkey.sh`
- Purpose: wrapper for `./run_vmtests.sh -t pkey`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: protection-key suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_process_madv.sh`
- Purpose: wrapper intended for a process_madvise-related suite, but the selector is `./run_vmtests.sh -t mmap`.
- Important symbols/config: shell boilerplate only.
- Dependencies: `run_vmtests.sh`.
- Integration role: launcher script, but current selector does not match filename intent.
- Risks: likely manifest/typo risk: it appears to dispatch the `mmap` test group instead of `process_madv`.
- Study notes: worth checking against surrounding build/run scripts before trusting this wrapper.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_process_mrelease.sh`
- Purpose: wrapper for `./run_vmtests.sh -t process_mrelease`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: process_mrelease suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_rmap.sh`
- Purpose: wrapper for `./run_vmtests.sh -t rmap`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: reverse-mapping suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_soft_dirty.sh`
- Purpose: wrapper for `./run_vmtests.sh -t soft_dirty`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: soft-dirty suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_thp.sh`
- Purpose: wrapper for `./run_vmtests.sh -t thp`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: THP suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_userfaultfd.sh`
- Purpose: wrapper for `./run_vmtests.sh -t userfaultfd`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: userfaultfd suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_vma_merge.sh`
- Purpose: wrapper for `./run_vmtests.sh -t vma_merge`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: VMA-merge suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksft_vmalloc.sh`
- Purpose: wrapper for `./run_vmtests.sh -t vmalloc`.
- Important symbols/config: none beyond shell boilerplate.
- Dependencies: `run_vmtests.sh`.
- Integration role: vmalloc suite launcher.
- Risks: delegated runner.
- Study notes: category-only.

## `sources/bpf-next/tools/testing/selftests/mm/ksm_functional_tests.c`
- Purpose: functional KSM test suite covering merge/unmerge, zero-page accounting, discarded pages, UFFD-WP interaction, `prctl(PR_SET/GET_MEMORY_MERGE)`, inheritance across fork/exec, `PROT_NONE`, and per-process KSM counters.
- Important symbols/config: `mmap_and_merge_range()` is the core test primitive; merge modes are `PRCTL`, `MADVISE`, or none; `range_maps_duplicates()` uses pagemap PFNs to infer merging; tests also manipulate ksmd run state and scan frequency through sysfs.
- Dependencies: `kselftest.h`, `vm_util.h`, pagemap access, `/sys/kernel/mm/ksm/*`, `/proc/self/ksm_*`, `/proc/self/mem`, optional `userfaultfd` write-protect support.
- Integration role: user-space validation for both memory advice API and process-level KSM control API, including counters exported through procfs.
- Risks: depends on privileged or enabled pagemap/KSM interfaces; dedup detection is heuristic (“same PFN twice”); tests that stop/start ksmd or change scanning parameters affect global state.
- Study notes: the strongest organizing idea is “establish merged range, perturb it, then prove unmerge/counter semantics”; fork/exec tests specifically validate inheritance of the process-wide KSM opt-in flag, not inherited merged-page counts.
