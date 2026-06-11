## `sources/bpf-next/mm/hugetlb.c`
- Purpose: core HugeTLB implementation for pool management, reservations, VMA/page-table operations, boot-time preallocation, runtime resize/demotion, fault handling, and hugetlbfs integration.
- Important symbols/state: global `hstates[]`, `default_hstate_idx`, `hugetlb_lock`, per-size `struct hstate` counters/lists, `hugetlb_fault_mutex_table`, reservation metadata (`struct resv_map`, `struct file_region`), per-VMA lock helpers, subpool accounting (`struct hugepage_subpool`), and boot-time command-line parsing for `hugepages`, `hugepagesz`, `default_hugepagesz`, `hugepage_alloc_threads`.
- Dependencies: tightly coupled to `hugetlb_vmemmap` optimization/restore, hugetlb cgroup charging, CMA-backed gigantic allocation, mempolicy/cpuset NUMA placement, page migration/hwpoison, mmu notifier/TLB code, and hugetlbfs inode/VMA helpers from other headers.
- Integration role: this is the central control plane. Other files provide policy or helpers, but this file owns the state machine for reserve accounting, folio lifecycle, VMA open/close/split/zap, COW/unshare fault paths, page-cache insertion, PMD sharing/unsharing, and sysfs/sysctl/cgroup init wiring during `hugetlb_init()`.
- Risks: reservation semantics differ for shared vs private mappings and are intentionally inverted for private maps; many paths depend on precise `region_chg`/`region_add`/`region_abort` pairing; lock ordering spans `hugetlb_lock`, per-VMA rwsems, `i_mmap` locks, page-table locks, and fault mutexes; HVO/vmemmap restore failures can turn frees into surplus retention; boot-time gigantic allocation has separate behavior from runtime pages.
- Study notes: follow these clusters separately: `resv_map` range accounting, `alloc_hugetlb_folio()` and `free_huge_folio()`, boot allocation (`hugetlb_bootmem_alloc` / `hugetlb_hstate_alloc_pages*`), fault path (`hugetlb_fault` -> `hugetlb_no_page` / `hugetlb_wp`), and PMD sharing helpers. Those are the dominant invariants.

## `sources/bpf-next/mm/hugetlb_cgroup.c`
- Purpose: hugetlb-specific cgroup controller implementation for both actual usage and reservation usage, with cgroup v1/v2 file interfaces.
- Important symbols/state: `root_h_cgroup`, per-hstate `page_counter` arrays `hugepage[]` and `rsvd_hugepage[]`, per-node usage storage `nodeinfo[]`, event counters/files, and generated `struct cftype` tables from `hugetlb_dfl_tmpl` / `hugetlb_legacy_tmpl`.
- Dependencies: uses generic cgroup/page-counter APIs, `for_each_hstate`, folio cgroup tags from hugetlb core, and reservation metadata (`resv_map`, `file_region`) for deferred uncharge.
- Integration role: hugetlb core calls charge/commit/uncharge helpers around reservation creation, folio allocation, folio free, migration, and VMA teardown. This file also registers the user-visible cgroup knobs and stats for each hugepage size.
- Risks: reservation charges carry `css` refs and are not reparented, so refcount handling is subtle; usage migration during cgroup offline walks active hugepage lists under `hugetlb_lock`; node usage is maintained manually and depends on callers holding the right lock; file-region uncharge behavior differs from private-map `resv_map` uncharge behavior.
- Study notes: the API shape matters: `charge_cgroup*()` reserves counter space, `commit_charge*()` binds the folio to the cgroup, `uncharge_*()` releases either folio-backed or reservation-only state. The file-generation macros encode per-hstate files without hardcoding each size.

## `sources/bpf-next/mm/hugetlb_cma.c`
- Purpose: optional CMA-backed allocation path for HugeTLB, mainly for gigantic pages that buddy/runtime allocation may not support well.
- Important symbols/state: per-node `hugetlb_cma[]`, boot-time size config `hugetlb_cma_size_in_node[]`, global `hugetlb_cma_size`, and `hugetlb_cma_only` policy flag.
- Dependencies: CMA APIs (`cma_alloc_frozen_compound`, `cma_reserve_early`, `cma_declare_contiguous_multi`), bootmem node discovery from hugetlb core, and architecture hook `arch_hugetlb_cma_order()`.
- Integration role: hugetlb core uses this file for frozen folio allocation/free, boot-time gigantic page reservation, and policy decisions such as “CMA only” vs fallback to contiguous allocator/buddy paths.
- Risks: boot-time parsing permits per-node sizes and global sizes, so validation is important; unsupported architectures silently disable the feature via `arch_hugetlb_cma_order()==0`; exclusive CMA mode materially changes boot/runtime allocation behavior for gigantic hstates.
- Study notes: separate the three phases: command-line parse, CMA region reservation in `hugetlb_cma_reserve()`, and runtime allocation/free helpers. The code assumes CMA is primarily for gigantic pages.

## `sources/bpf-next/mm/hugetlb_cma.h`
- Purpose: internal CMA adapter header exposing hugetlb/CMA hooks and compile-time stubs.
- Important symbols/configuration: all interfaces are gated by `CONFIG_CMA`; non-CMA builds get inline no-op or `NULL`/`false`/`0` fallbacks.
- Dependencies: `struct folio`, `struct hstate`, `struct huge_bootmem_page`, `nodemask_t`; included by hugetlb core.
- Integration role: keeps hugetlb core free of `#ifdef CONFIG_CMA` noise by centralizing the conditional ABI.
- Risks: callers must treat stub returns as feature absence, not errors; semantics differ between “feature unavailable” and “allocation failed”.
- Study notes: useful as the minimal contract for CMA support: allocate/free frozen folios, bootmem reservation, total-size/policy queries, and early-CMA decision logic.

## `sources/bpf-next/mm/hugetlb_internal.h`
- Purpose: small internal helper header for hugetlb runtime decisions and exported intra-mm helpers.
- Important symbols: `hstate_is_gigantic_no_runtime()`, node-rotation helpers for balanced per-node allocate/free, iterator macros `for_each_node_mask_to_alloc` and `for_each_node_mask_to_free`, plus prototypes for pool mutation and sysfs/sysctl entry points.
- Dependencies: `struct hstate`, nodemask helpers, public hugetlb headers, hugetlb cgroup types.
- Integration role: shared glue between core, sysfs, and sysctl code; especially important for node-balanced pool growth/shrink logic.
- Risks: iteration helpers mutate “next node” state as a side effect, so callers rely on that round-robin behavior for balancing; the “gigantic without runtime support” check gates many slow/error paths elsewhere.
- Study notes: this file is mostly policy shorthand. Reading it early helps decode the allocation/free loops in `hugetlb.c`.

## `sources/bpf-next/mm/hugetlb_sysctl.c`
- Purpose: `/proc/sys/vm` control surface for default-hstate HugeTLB knobs.
- Important symbols/configuration: `movable_gigantic_pages`, handlers for `nr_hugepages`, `nr_hugepages_mempolicy` (NUMA only), `nr_overcommit_hugepages`, and `hugetlb_shm_group`; `hugetlb_table[]` is registered under `vm`.
- Dependencies: sysctl core, `__nr_hugepages_store_common()` from hugetlb core, `hugetlb_lock`, and `hstate_is_gigantic_no_runtime()`.
- Integration role: thin adapter layer from sysctl text I/O into hugetlb core pool resizing/accounting.
- Risks: only the default hstate is exposed here; writes go through shared core logic, so resize-side locking/validation is not local to this file; overcommit changes are rejected for gigantic pages without runtime support.
- Study notes: the custom `proc_hugetlb_doulongvec_minmax()` avoids races by copying the table before dispatching to generic sysctl parsing.

## `sources/bpf-next/mm/hugetlb_sysfs.c`
- Purpose: sysfs interface for per-hstate and per-node HugeTLB attributes, including demotion controls.
- Important symbols/configuration: global `hugepages_kobj`, per-hstate `hstate_kobjs[]`, attribute groups for counts and demotion, NUMA-only per-node `node_hstate` objects, and `hugetlb_sysfs_add_hstate()` / `hugetlb_register_node()`.
- Dependencies: hugetlb core counters and resize helpers, vmemmap/demotion helpers, node device/kobject infrastructure, NUMA node enumeration.
- Integration role: exposes runtime introspection and control such as `nr_hugepages`, `free_hugepages`, `resv_hugepages`, `surplus_hugepages`, `nr_overcommit_hugepages`, `demote`, and `demote_size` for each hugepage size and optionally each node.
- Risks: sysfs writes can trigger heavy pool mutation and demotion; per-node and global views share the same underlying hstate accounting; demotion availability depends on `h->demote_order`, which is computed in core init and mutable later via sysfs.
- Study notes: sysfs and sysctl both funnel into the same core resize path. The NUMA path adds a second object hierarchy under node devices rather than duplicating state.
