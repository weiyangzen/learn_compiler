## `sources/bpf-next/mm/hugetlb_vmemmap.c`
Implements HugeTLB Vmemmap Optimization (HVO): remaps most `struct page` metadata for a hugetlb folio onto shared pages, then frees the redundant backing pages. Core pieces are `struct vmemmap_remap_walk`, `vmemmap_remap_range()`, split/remap helpers, and the public optimize/restore entry points for single folios, folio lists, and bootmem folios.

Key dependencies are kernel page-table walking (`walk_kernel_page_table_range`), `init_mm`, TLB flushing, sparsemem/bootmem helpers, and folio/zone metadata. Integration role is in hugetlb lifecycle management: split PMD mappings first, remap head/tail vmemmap entries, batch TLB flushes with `VMEMMAP_*_NO_TLB_FLUSH`, and fall back/rollback on partial failure via `vmemmap_restore_pte()`.

Main risks are subtle ordering and metadata-consistency bugs: writes are ordered with `smp_wmb()`, boot-time pre-HVO has strict alignment/zone constraints, and partial remap failures require restoring original PTEs from the saved page list. Study notes: follow the optimize/restore symmetry, the cached per-zone tail page from `vmemmap_get_tail()`, and how `folio_set_hugetlb_vmemmap_optimized()` is set before deferred TLB flushes to keep old/new metadata views coherent.

## `sources/bpf-next/mm/hugetlb_vmemmap.h`
Public HVO interface and feature gating. Defines `HUGETLB_VMEMMAP_RESERVE_SIZE/PAGES`, declares optimize/restore APIs when `CONFIG_HUGETLB_PAGE_OPTIMIZE_VMEMMAP` is enabled, and provides no-op stubs otherwise.

Important helpers are `hugetlb_vmemmap_size()`, `hugetlb_vmemmap_optimizable_size()`, and `hugetlb_vmemmap_optimizable()`. Integration role is to let the rest of mm/hugetlb code call HVO APIs unconditionally while compile-time config selects real behavior versus inert stubs.

Risk is mostly semantic: the “optimizable size” depends on `sizeof(struct page)` being power-of-two and larger huge pages yielding metadata beyond the reserved page. Study note: this header encodes the external contract; the `.c` file holds the complex remap logic.

## `sources/bpf-next/mm/hwpoison-inject.c`
Debug/testing module for software-injecting memory failures by PFN via debugfs. `hwpoison_inject()` validates privilege and PFN, optionally filters the target page/folio, then calls `memory_failure(..., MF_SW_SIMULATED)`; `hwpoison_unpoison()` calls `unpoison_memory()`.

Important controls are the debugfs knobs under `hwpoison/`: enable flag, device major/minor, page-flag mask/value, and optional memcg inode filter under `CONFIG_MEMCG`. Dependencies include memory-failure internals from `internal.h`, folio/page helpers, debugfs, and CAP_SYS_ADMIN.

Integration role is targeted fault injection for MM testing without hardware poison events. Risks are intentional races and limited scope: filtering is best-effort, non-LRU non-hugetlb pages are mostly unsupported except free buddy pages, and success may mask `-EOPNOTSUPP` as zero. Study note: the filter pipeline is simple and worth reading alongside `hwpoison_filter_register()` declarations in `internal.h`.

## `sources/bpf-next/mm/init-mm.c`
Defines the global `init_mm`, the kernel’s canonical `mm_struct`, and fills immutable-ish bootstrap fields. `setup_initial_init_mm()` sets code/data/brk ranges after early boot setup.

Important symbols are `init_mm`, `vma_dummy_vm_ops`, and architecture hook `INIT_MM_CONTEXT`. Dependencies are mm core types, maple tree init, locks, `swapper_pg_dir`, namespaces, and optional config fields like per-VMA lock and MM CID state.

Integration role is foundational: many kernel-only mappings and page-table operations in this subset use `init_mm` directly, including HVO and KASAN shadow setup. Risk is low here; this file is mostly static initialization, but layout/config fields must match broader mm expectations.

## `sources/bpf-next/mm/internal.h`
Large internal MM header exposing cross-file helpers, inline policies, constants, and forward declarations used throughout `mm/`. It spans VMA/anon_vma helpers, PTE batching, reclaim/allocation internals, sparsemem, compaction, hwpoison hooks, vmalloc, KASAN-adjacent helpers, and many config-gated declarations.

Important items in this subset include `pmd_install()`, page-buddy helpers, `prep/init_compound_tail()`, hwpoison registration prototypes, vmalloc mapping helpers, `get_order_from_str()`, `gup_must_unshare()`, and the many config-driven static inlines that collapse features to no-ops. Dependencies are broad by design; this header is the glue layer for mm implementation files.

Integration role is infrastructural rather than algorithmic. Risks are maintainability and hidden coupling: behavior changes significantly with config, many helpers assume exact locking or page state preconditions, and misuse can silently break MM invariants. Study note: for this work item, it is most useful as the declaration source behind HVO, hwpoison injection, ioremap/vmalloc, and KASAN/quarantine helpers.

## `sources/bpf-next/mm/interval_tree.c`
Instantiates interval-tree code for two MM uses: file-backed VMA overlap lookup in `mapping->i_mmap`, and anon-vma-chain overlap lookup. It relies on `INTERVAL_TREE_DEFINE(...)` macros rather than handwritten tree logic.

Key symbols are `vma_interval_tree`, `vma_interval_tree_insert_after()`, and the anon-vma wrappers `anon_vma_interval_tree_insert/remove/iter_*`. Dependencies are `linux/interval_tree_generic.h`, `struct vm_area_struct`, `struct anon_vma_chain`, and `vma_last_pgoff()` from broader mm headers.

Integration role is fast overlap queries for reverse mapping and file mapping management. Risk is tree augmentation correctness: `rb_subtree_last` must be updated carefully, especially in `vma_interval_tree_insert_after()`, which assumes equal start pgoff and manually walks the right subtree. Study note: the file is small because the generic macro does most of the heavy lifting.

## `sources/bpf-next/mm/ioremap.c`
Provides generic kernel IO-memory remap/unmap routines. `generic_ioremap_prot()` validates size and wraparound, page-aligns the request, allocates a vmalloc-style area, and installs page mappings with `ioremap_page_range()`; `generic_iounmap()` tears mappings down through `vunmap()` if the address is an ioremap area.

Important exported/public entry points are `ioremap_prot()` and `iounmap()` when the architecture does not override them. Dependencies are vmalloc infrastructure, `IOREMAP_START/END`, and architecture-specific lower-level mapping behavior.

Integration role is the default MM implementation used by drivers/arch code needing device memory mappings. Risks are mainly mapping correctness and lifecycle: executable or caching semantics come from `pgprot_t`, and only addresses recognized as ioremap space are unmapped by `generic_iounmap()`.

## `sources/bpf-next/mm/kasan/Makefile`
Build rules for KASAN runtime and tests. It disables sanitizer recursion (`KASAN_SANITIZE := n`, `UBSAN_SANITIZE := n`, `KCOV_INSTRUMENT := n`), strips ftrace from runtime objects, sets runtime CFLAGS like `-fno-conserve-stack`, `-fno-stack-protector`, and `-DDISABLE_BRANCH_PROFILING`, and wires object lists per KASAN mode.

Important configuration switches are `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_KUNIT_TEST`, `CONFIG_RUST`, and `CONFIG_CC_HAS_KASAN_MEMINTRINSIC_PREFIX`. Integration role is binary-tooling critical: these flags shape compiler instrumentation and prevent recursion/ABI mismatches in runtime handlers.

Risk is build-mode sensitivity: wrong instrumentation settings can make the sanitizer recursively instrument itself or break memintrinsic coverage. Study note: this file explains why runtime `.c` files are hand-built with special compiler options.

## `sources/bpf-next/mm/kasan/common.c`
Common KASAN runtime shared across modes. It handles slab/page poison and unpoison paths, stack collection, per-task enable/disable for generic/SW-tags, object tag assignment, large allocation handling, mempool hooks, vmalloc bulk unpoison helpers, and generic allocation/free bookkeeping.

Important symbols include `kasan_save_stack()`, `kasan_set_track()`, `__kasan_[un]poison_pages()`, `__kasan_slab_alloc/free()`, `__kasan_kmalloc[_large|_krealloc]()`, and `__kasan_mempool_*()`. Dependencies are the private KASAN API in `kasan.h`, slab internals, stack depot, task state, and KFENCE bypasses.

Integration role is the allocator-facing half of KASAN: slab/page allocators call these hooks to maintain poisoned state and metadata. Risks center on mode-specific semantics: generic mode uses per-object metadata and quarantine, tag-based modes rely on pointer/memory tags, and constructor/RCU caches need stable tag reuse. Study note: `assign_tag()` and the split between redzone poisoning versus alloc/free metadata are key to understanding mode differences.

## `sources/bpf-next/mm/kasan/generic.c`
Implements the classic shadow-memory KASAN mode. It initializes generic mode with `kasan_init_generic()`, performs fine-grained poison checks through `memory_is_poisoned_*()` and `check_region_inline()`, exports compiler ABI entry points like `__asan_load*`/`__asan_store*`, and manages generic-mode metadata sizing and access.

Important pieces are `kasan_check_range()`, `kasan_byte_accessible()`, `__asan_alloca_poison()/__asan_allocas_unpoison()`, `kasan_cache_create()`, and alloc/free metadata helpers like `kasan_get_alloc_meta()` and `kasan_save_free_info()`. Dependencies are shadow translation macros from `kasan.h`, slab internals, quarantine, and compiler-emitted ABI symbols.

Integration role is both runtime checker and compiler ABI target for generic KASAN instrumentation. Risks are ABI rigidity and metadata layout correctness: several structs/functions are explicitly compiler ABI and must not change, and cache sizing logic must account for slub debug, constructors, and RCU-safe caches without overflowing `KMALLOC_MAX_SIZE`.

## `sources/bpf-next/mm/kasan/hw_tags.c`
Implements hardware tag-based KASAN runtime policy, mainly for architectures with MTE-like support. It parses early boot params (`kasan=`, `kasan.mode=`, `kasan.vmalloc=`, `kasan.write_only=`, page-alloc sampling knobs), initializes per-CPU and boot-CPU tag checking, manages vmalloc tagging, and exposes KUnit-only helpers.

Important symbols are global mode/config state (`kasan_mode`, `kasan_flag_vmalloc`, sampling globals), `kasan_init_hw_tags()`, `kasan_init_hw_tags_cpu()`, `__kasan_unpoison_vmalloc()`, and `kasan_enable_hw_tags()`. Dependencies are architecture tag-check enable/disable hooks abstracted in `kasan.h`, static keys, vmalloc/page metadata, and `system_supports_mte()`.

Integration role is policy/configuration around the hardware-tag engine rather than generic checking logic. Risks are platform-feature sensitivity and partial coverage: non-`VM_ALLOC` or executable vmalloc mappings are intentionally not tagged, write-only mode may be unsupported and is disabled lazily, and page-alloc sampling deliberately skips some poison/unpoison work.

## `sources/bpf-next/mm/kasan/init.c`
Builds and tears down early KASAN shadow page tables. It uses a single `kasan_early_shadow_page` and static early page-table arrays as bootstrap mappings, allocates real intermediate tables as needed, populates shadow coverage with read-only zero-shadow mappings, and can later remove those placeholder mappings.

Important functions are `kasan_populate_early_shadow()`, `kasan_add_zero_shadow()`, `kasan_remove_zero_shadow()`, plus the level-specific `zero_*_populate()` and `kasan_remove_*_table()` helpers. Dependencies are `init_mm`, kernel page-table alloc/populate primitives, memblock early allocation, and address translation macros from `kasan.h`.

Integration role is early boot infrastructure for generic/SW-tag shadow-backed modes and for later zero-shadow coverage of regions KASAN allows but does not fully manage. Risks are page-table-level correctness and alignment: this code assumes exact shadow-region granularity and must not accidentally free non-early tables.

## `sources/bpf-next/mm/kasan/kasan.h`
Private KASAN runtime header defining mode-independent and mode-specific contracts. It centralizes granule constants, poison codes, compiler-ABI structs (`kasan_source_location`, `kasan_global`), alloc/free metadata structs for generic mode, stack-ring types for tag modes, tagging helpers, exported function declarations, and numerous config-gated inline behaviors.

Important configuration split points are `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_VMALLOC`, `CONFIG_KASAN_STACK`, and `CONFIG_KASAN_KUNIT_TEST`. Integration role is critical ABI surface: compiler-emitted `__asan_*`/`__hwasan_*` calls, architecture tag hooks, metadata layout, and helper semantics all route through this header.

Risk is extremely high for incompatible edits: comments explicitly mark several layouts as compiler ABI and note mode-specific invariants. Study note: this is the best file for understanding how generic shadow mode and tag-based modes present a unified interface to allocators and compiler instrumentation.

## `sources/bpf-next/mm/kasan/kasan_test_c.c`
Large KUnit suite exercising KASAN detection behavior across slab, page alloc, vmalloc, mempool, strings/memintrinsics, atomics, bitops, globals/stack/alloca, usercopy, RCU/workqueue, and config-specific edge cases. It uses console trace probing plus `KUNIT_EXPECT_KASAN_*` macros to assert whether an expression should emit a KASAN report.

Important mechanics are suite init/exit hooks, temporary multi-shot enablement, re-enabling HW tag checks after synchronous faults, and many config guards such as `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_VMALLOC`, `CONFIG_SLUB_RCU_DEBUG`, `CONFIG_RUST`, and `CONFIG_CC_HAS_KASAN_MEMINTRINSIC_PREFIX`. Dependencies include KUnit, tracepoints, allocators, vmalloc, usercopy, and KASAN test helpers.

Integration role is regression coverage for sanitizer semantics and for compiler/runtime integration. Risks are test fragility by mode and architecture: many cases intentionally skip on unsupported configs or known compiler/platform limitations, and some tests rely on quarantine or exact granule behavior.

## `sources/bpf-next/mm/kasan/kasan_test_rust.rs`
Minimal Rust helper used by the KUnit suite to verify Rust code is sanitized by KASAN. It allocates a `KVec<u8>`, stores a pointer into the buffer, drops the vector, and dereferences the stale pointer in `kasan_test_rust_uaf()`.

Important details are the exported `#[no_mangle] extern "C"` ABI and use of `kernel::prelude::*`. Integration role is narrow but valuable: it gives the C KUnit suite a callable Rust UAF primitive to validate Rust-side instrumentation.

Risk is intentional UB for testing; otherwise the file is straightforward. Study note: this is purely a cross-language smoke test, not a general Rust KASAN runtime component.

## `sources/bpf-next/mm/kasan/quarantine.c`
Implements generic-KASAN quarantine: freed slab objects are held in per-CPU and global FIFO-like queues before actual reuse, improving UAF detection. Core structures are `qlist_head`, per-CPU `cpu_quarantine`, global batch array, and `remove_cache_srcu` for safe cache-wide eviction.

Important functions are `kasan_quarantine_put()`, `kasan_quarantine_reduce()`, `kasan_quarantine_remove_cache()`, and CPU hotplug hooks that toggle per-CPU queue availability. Dependencies include slab internals, per-CPU data, raw spinlocks, SRCU, cpuhotplug, and `kasan_get_free_meta()` metadata.

Integration role is allocator-side delayed reuse for generic mode only; tag-based modes bypass it. Risks are concurrency-heavy: IRQ disabling, SRCU protection, CPU offline handling, and cache-specific draining all exist to avoid losing quarantined objects or corrupting queues. Study note: the separation between per-CPU fast path and batched global reclamation is the main design to understand.
