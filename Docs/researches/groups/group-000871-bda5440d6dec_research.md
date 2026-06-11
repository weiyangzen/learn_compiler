## `sources/bpf-next/arch/s390/kvm/dat.h`
Defines the s390 KVM guest-DAT model: software-visible PTE/CRSTE/PGSTE layouts, table container structs, walk APIs, MMU cache objects, and a large set of helpers for atomic entry replacement, origin decoding, slot/token encoding, and TLB invalidation. This is the core ABI-like header for all guest mapping code in this subset.

Important symbols/configuration:
- Token/empty-hole encodings: `_DAT_TOKEN_*`, `_CRSTE_*`, `_PTE_EMPTY`, `_PMD_EMPTY`.
- Walk contract: `enum dat_walk_flags`, `struct dat_walk_ops`, `struct dat_walk`, `dat_entry_walk()`, `_dat_walk_gfn_range()`.
- Entry representations: `union pte`, `union pgste`, `union pmd/pud/p4d/pgd`, `union crste`, `union skey`, plus constructors `_pte()`, `_crste_fc0()`, `_crste_fc1()`.
- Page-table containers: `struct crst_table`, `struct page_table`; size `static_assert`s make layout correctness critical.
- Fault/memory-cache plumbing: `struct guest_fault`, `struct kvm_s390_mmu_cache`, `kvm_s390_new_mmu_cache()`, alloc/free helpers.
- Atomic update and invalidation helpers: `__dat_ptep_xchg()`, `dat_crstep_xchg_atomic()`, `crdte_crste()`, `idte_crste()`, `pgste_get_lock()/pgste_set_unlock()`.

Dependencies and integration role:
- Pulls in s390 table-bit definitions from `<asm/dat-bits.h>` and TLB ops from `<asm/tlbflush.h>`.
- Used directly by `faultin.*`, `gaccess.*`, and `gmap.*` for page-table walking, guest fault resolution, shadowing, dirty/young tracking, CMMA/storage key handling, and prefix/VSIE notifications.
- Inline helpers encode important invariants shared across the subsystem, especially around large-page vs normal-page handling.

Risks:
- Bitfield unions are architecture-layout-sensitive; mistakes here would corrupt guest mappings or storage-key state.
- Concurrency is subtle: PGSTE locking, atomic CRSTE exchange, and notification-bit preservation must remain consistent with callers.
- Generic macros like `_CRSTE`, `_CRSTEP`, `_CRSTP` improve reuse but make type misuse harder to spot during review.

Study notes:
- Read `union pte`, `union pgste`, and `union crste` first; most later code manipulates these fields directly.
- Track the distinction between hardware bits (`h.*`) and software bits (`s.*`), especially `p`, `i`, `d`, `y`, `sd`, `prefix_notif`, and `vsie_notif`.
- The walk API plus `guest_fault` is the main bridge between translation, fault-in, and gmap linking.

## `sources/bpf-next/arch/s390/kvm/diag.c`
Implements in-kernel handling for selected s390 `DIAG` instructions intercepted by SIE: page release, page-reference service, time-slice/yield hints, IPL/reset requests, and virtio-ccw hypercalls.

Important symbols/configuration:
- `diag_release_pages()` handles `diag 0x10` by discarding host mappings over guest ranges, with explicit prefix-page splitting.
- `__diag_page_ref_service()` handles `diag 0x258` token/cancel subcodes and populates `vcpu->arch.pfault_*`.
- `__diag_time_slice_end()` / `__diag_time_slice_end_directed()` implement `diag 0x44` and `0x9c` yielding, with forwarding throttled by `diag9c_forwarding_overrun()`.
- `__diag_ipl_functions()` handles `diag 0x308` reset/clear-reset requests and exits to userspace with `KVM_EXIT_S390_RESET`.
- `__diag_virtio_hypercall()` handles `diag 0x500` by writing to `KVM_VIRTIO_CCW_NOTIFY_BUS`.
- `kvm_s390_handle_diag()` is the opcode dispatcher after a problem-state privilege check.

Dependencies and integration role:
- Depends on guest-memory helpers from `gaccess.h`, gmap discard hooks, memslot iteration, and KVM tracing/event/stat infrastructure.
- Feeds into interrupt/intercept handling via `intercept.c -> handle_instruction()`.
- Couples guest architectural behavior to userspace exits (`-EREMOTE`, `-EOPNOTSUPP`) and in-kernel I/O bus delivery.

Risks:
- Prefix handling in `diag_release_pages()` is easy to get wrong because guest real/absolute page 0/1 are remapped around the prefix area.
- `forward_cnt`/`cur_slice` are file-static globals; behavior depends on external throttling config and assumes acceptable global contention.
- Page-reference service must preserve architecture-mandated return codes instead of just failing generically.

Study notes:
- The return-value convention matters: some unhandled cases intentionally bubble to userspace via `-EOPNOTSUPP`.
- For `diag 0x258`, note the split between architectural validation, memslot validation, and pfault state machine updates.
- For `diag 0x308`, this code sets reset flags but leaves actual reset handling to userspace.

## `sources/bpf-next/arch/s390/kvm/faultin.c`
Provides the main slow-path guest fault-in routine for KVM/s390 gmapped memory and a smaller helper for directly pinning a guest page.

Important symbols/configuration:
- `kvm_s390_faultin_gfn()` resolves a `struct guest_fault` against either a vCPU gmap or a VM gmap.
- Handles `FOLL_WRITE` and optional async page fault setup via `FOLL_NOWAIT` and `kvm_arch_setup_async_pf()`.
- Uses `gmap_try_fixup_minor()` first under `mmu_lock` read side for fast young/dirty faults.
- Uses `__kvm_faultin_pfn()`, `mmu_invalidate_seq`, `mmu_invalidate_retry_gfn_*()`, and `gmap_link()` for the full slow path.
- `kvm_s390_get_guest_page()` is a simpler helper that only pins/resolves the page and populates `guest_fault`.

Dependencies and integration role:
- Central bridge between generic KVM PFN fault-in and s390-specific gmap linking.
- Consumes `guest_fault` and `kvm_s390_mmu_cache` from `dat.h`; invokes `gmap.c` routines to actually install mappings.
- Used by guest access paths (`gaccess.c`) and intercept handlers needing ensured mappings.

Risks:
- Retry logic is subtle: page references must be released on all invalidate races and on all post-link exits.
- Async pfault setup is only valid in vCPU context; the function explicitly rejects pfault attempts without a `vcpu`.
- `rc == -ENOMEM` is handled by topping up MMU cache and retrying; other transient paths return `-EAGAIN`.

Study notes:
- The sequencing around `mmu_invalidate_seq`, `smp_rmb()`, and safe/unsafe retry checks is the core correctness mechanism.
- `guest_fault.valid` is only set once the fault data is safe to consume under the lock.
- The callback embedded in `guest_fault` is executed later by gmap/link or minor-fault fixup logic, not by this file directly.

## `sources/bpf-next/arch/s390/kvm/faultin.h`
Small wrapper header around guest fault-in routines, plus helpers for multi-page acquisition, retry checks, and page release.

Important symbols/configuration:
- Public declarations: `kvm_s390_faultin_gfn()`, `kvm_s390_get_guest_page()`.
- Convenience wrapper: `kvm_s390_faultin_gfn_simple()`.
- `kvm_s390_get_guest_page_and_read_gpa()` reads an `unsigned long` directly from a resolved guest physical address.
- Bulk lifecycle helpers: `kvm_s390_release_multiple()`, `kvm_s390_multiple_faults_need_retry()`, `kvm_s390_get_guest_pages()`.
- Array macros simplify fixed-size call sites.

Dependencies and integration role:
- Includes `dat.h` for `guest_fault`.
- Used heavily in `gaccess.c` and `gmap.c` where page-table walks pin several guest table pages and later must release/retry them coherently.

Risks:
- `kvm_s390_get_guest_page_and_read_gpa()` dereferences host virtual memory from `pfn`; caller must ensure lifetime until release.
- Bulk helpers assume `guest_fault.page` ownership semantics compatible with `kvm_release_faultin_page()`.

Study notes:
- This header encodes standard patterns used by shadow page-table walks: pin N pages, check invalidate sequence, then release as a batch.
- The `_unsafe` vs safe retry distinction maps directly to whether `mmu_lock` is already held.

## `sources/bpf-next/arch/s390/kvm/gaccess.c`
Implements guest memory translation and access semantics for s390 KVM: ASCE selection, DAT walks, key protection, low-address protection, guest logical/real/absolute access, cmpxchg-with-key, and VSIE shadow fault construction.

Important symbols/configuration:
- Locking for IPTE synchronization: `ipte_lock_*()`, `ipte_unlock_*()`, `ipte_lock_held()`.
- Address-space selection: `ar_translation()`, `get_vcpu_asce()`.
- Exception shaping: `trans_exc_ending()`, `trans_exc()`, `enum prot_type`.
- Core translation engine: `guest_translate_gva()` and `guest_range_to_gpas()`.
- Access helpers:
  - `access_guest_abs_with_key()`
  - `access_guest_with_key()`
  - `access_guest_real()`
  - `cmpxchg_guest_abs_with_key()`
  - `guest_translate_address_with_key()`
  - `check_gva_range()` / `check_gpa_range()`
- Storage-key aware copying uses `mvcos_key()` and fault-in callbacks.
- Shadow fault path: `walk_guest_tables()`, `_gaccess_do_shadow()`, `gaccess_shadow_fault()`.

Dependencies and integration role:
- Uses `dat.h` entry/table helpers, `faultin.h` page pinning, and `gmap.h` mapping/shadow APIs.
- Called by instruction emulation, diagnose handling, debug/per logic, and shadow-gmap machinery.
- Encapsulates architectural DAT/key semantics so higher-level handlers can request reads/writes without reimplementing translation.

Risks:
- Translation logic is architecture-dense; errors in ASCE type checks, EDAT handling, or protection propagation would misinject exceptions.
- `access_guest_with_key()` deliberately bypasses software key checks during translation and relies on hardware move instructions later; that split is efficient but non-obvious.
- Shadow-fault path mixes MMU invalidation checks, host/guest reverse mappings, and PGSTE/CRSTE updates under multiple locks.

Study notes:
- Separate the file mentally into three parts: translation/protection, actual copying/cmpxchg, and shadow page-table construction.
- `guest_translate_gva()` and `walk_guest_tables()` are parallel but not identical: one computes architectural translation for access, the other pins guest page-table pages for shadowing.
- Watch the distinction between guest logical, effective, real, and absolute addresses throughout.

## `sources/bpf-next/arch/s390/kvm/gaccess.h`
Public interface for guest memory access and translation helpers, plus inline helpers for lowcore, logical-to-effective conversion, and real-to-absolute prefix handling.

Important symbols/configuration:
- Address conversion inlines: `_kvm_s390_real_to_abs()`, `kvm_s390_real_to_abs()`, `_kvm_s390_logical_to_effective()`, `kvm_s390_logical_to_effective()`.
- Public modes: `enum gacc_mode { GACC_FETCH, GACC_STORE, GACC_IFETCH }`.
- High-level APIs: `write_guest*`, `read_guest*`, `access_guest_*`, `guest_translate_address_with_key()`, `check_*_range()`, `cmpxchg_guest_abs_with_key()`.
- Lowcore-specific accessors: `put_guest_lc`, `write_guest_lc()`, `read_guest_lc()`.
- Shadow-fault metadata: `union mvpg_pei`, `gaccess_shadow_fault()`.

Dependencies and integration role:
- Sits above `gaccess.c` and is included by instruction/intercept/debug code.
- Encodes a major contract: positive returns are guest program-interruption codes, negative returns are host/kernel failures.

Risks:
- Several helpers intentionally bypass protection checks (`*_lc`, `*_abs`, `*_real`); callers must choose the right API.
- Inline wrappers use current PSW key/addressing mode, so misuse in the wrong context can produce guest-visible semantic bugs.

Study notes:
- The comments are important here: they distinguish instruction emulation use cases where no partial guest write is allowed from raw-copy helpers where partial writes are acceptable.
- `GACC_IFETCH` is semantically distinct from plain fetch because instruction access may use primary space in some PSW states.

## `sources/bpf-next/arch/s390/kvm/gmap.c`
Implements guest address-space objects (`gmap`), mapping/unmapping, huge-page linking, dirty/young tracking, storage-key enablement, shadow-gmap creation/invalidation, ucontrol per-vCPU address-space translation, and PV page-destroy walks.

Important symbols/configuration:
- Lifecycle and topology: `gmap_new()`, `gmap_new_child()`, `gmap_add_child()`, `gmap_remove_child()`, `gmap_dispose()`, `gmap_set_limit()`, `s390_replace_asce()`.
- Unmap/aging/dirty sync walkers: `gmap_age_gfn()`, `gmap_unmap_gfn_range()`, `gmap_sync_dirty_log()`.
- Fault handling/linking: `gmap_try_fixup_minor()`, `gmap_link()`, `_gmap_link()`, `gmap_1m_allowed()`.
- Ucontrol support: `gmap_ucas_translate()`, `gmap_ucas_map()`, `gmap_ucas_unmap()`.
- Shadowing and reverse mappings:
  - `gmap_insert_rmap()`, `gmap_protect_rmap()`
  - `gaccess_shadow_fault()` companion logic via `_gmap_handle_vsie_unshadow_event()`
  - `gmap_create_shadow()`, `gmap_unshadow()`, `gmap_find_shadow()`
- Maintenance helpers: `gmap_split_huge_pages()`, `gmap_enable_skeys()`, `gmap_pv_destroy_range()`, `gmap_set_cmma_all_dirty()`.

Dependencies and integration role:
- Heavy consumer of `dat.h` walking/exchange APIs and `faultin.h` page pinning.
- Central owner of `struct gmap` semantics declared in `gmap.h`.
- Serves as the backing implementation for fault resolution (`faultin.c`), guest access shadow faults (`gaccess.c`), and wider KVM mmu invalidation flows.

Risks:
- Child/shadow invalidation is concurrency-heavy: `children_lock`, `host_to_rmap_lock`, `mmu_lock`, and refcounts all interact.
- `s390_replace_asce()` explicitly forbids SEGMENT ASCE replacement because reverse mappings would become stale.
- Huge-page handling is asymmetric: 2G hugepages are hard-disabled here (`gmap_2g_allowed()` returns false), so behavior depends on future implementation.
- Reverse-map storage still uses radix trees; duplicate suppression and teardown correctness are critical.

Study notes:
- Follow three recurring patterns: DAT walk callbacks, atomic entry exchange with notification side effects, and invalidate/retry loops.
- Shadow gmapps are not mere copies: they are protected mirrors that rely on reverse mappings to unshadow on host-table mutations.
- Minor faults are resolved without full fault-in if only young/dirty state needs repair.

## `sources/bpf-next/arch/s390/kvm/gmap.h`
Declares `struct gmap`, flag meanings, public APIs, and inline wrappers that combine DAT entry exchange with prefix/VSIE invalidation side effects.

Important symbols/configuration:
- `enum gmap_flags` describes shadow/ucontrol/ownership/hugepage/storage-key/CMMA/export behaviors.
- `struct gmap` stores ASCE, parent/children topology, shadow metadata, reverse mappings, and refcount.
- Public APIs mirror the implementation in `gmap.c`.
- Inline policy helpers: `uses_skeys()`, `uses_cmm()`, `pfault_enabled()`, `is_ucontrol()`, `is_shadow()`, `owns_page_tables()`.
- Refcount lifecycle: `gmap_get()`, `gmap_put()`.
- Side-effectful swap helpers: `_gmap_ptep_xchg()`, `gmap_ptep_xchg()`, `_gmap_crstep_xchg_atomic()`, `gmap_crstep_xchg_atomic()`.
- Shadow identity helper: `gmap_is_shadow_valid()`.

Dependencies and integration role:
- Extends `dat.h` abstractions with gmap-specific policy, especially prefix invalidation and VSIE unshadow propagation.
- Used by `gaccess.c`, `faultin.c`, and `gmap.c` implementation sites that need those exchange wrappers inline.

Risks:
- Inline swap helpers are not simple wrappers; they trigger prefix unmapping, VSIE invalidation, and host dirty-page marking. Misusing raw DAT swap functions instead would bypass required side effects.
- `gmap_put()` directly disposes on refcount reaching zero, so callers must obey parent/child teardown rules.

Study notes:
- The most important material is not the struct layout but the invariants inside `_gmap_ptep_xchg()` and `_gmap_crstep_xchg_atomic()`.
- `needs_lock` variants indicate whether the caller already holds `children_lock`; that distinction matters during shadow-fault construction.

## `sources/bpf-next/arch/s390/kvm/guestdbg.c`
Implements KVM/s390 guest debugging support around PER events: hardware breakpoints/watchpoints import, guest PER register patching, event filtering, and debug-exit preparation.

Important symbols/configuration:
- Range handling: `extend_address_range()` merges watched ranges, including wraparound intervals.
- PER setup: `enable_all_hw_bp()`, `enable_all_hw_wp()`, `kvm_s390_backup_guest_per_regs()`, `kvm_s390_restore_guest_per_regs()`, `kvm_s390_patch_guest_per_regs()`.
- Userspace debug import/cleanup: `kvm_s390_import_bp_data()`, `kvm_s390_clear_bp_data()`, plus `__import_wp_info()`.
- Event classification: `find_hw_bp()`, `any_wp_changed()`, `debug_exit_required()`, `per_fetched_addr()`, `filter_guest_per_event()`.
- Main handlers: `kvm_s390_handle_per_ifetch_icpt()` and `kvm_s390_handle_per_event()`.

Dependencies and integration role:
- Uses guest access helpers from `gaccess.h` to fetch instruction bytes and watchpoint contents.
- Consumed from `intercept.c` when PER-related program interrupts or ifetch intercept status are present.
- Bridges generic KVM guest debug config (`struct kvm_guest_debug`) into s390 PER register programming and exit metadata.

Risks:
- Watchpoint change detection allocates and rereads guest memory on demand; failures silently skip detection in some cases.
- Breakpoint matching around EXECUTE/EXECUTE RELATIVE LONG is tricky; `per_fetched_addr()` reconstructs fetched instruction address manually.
- Some TODOs remain around guest PER enablement and altered-address filtering.

Study notes:
- Distinguish host-requested debug exits from guest-visible PER injections; the file tries to support both simultaneously.
- `last_bp` is used to suppress duplicate breakpoint exits when PER reports overlapping PC/PER-address cases.
- The code heavily depends on CR9/CR10/CR11 PER semantics.

## `sources/bpf-next/arch/s390/kvm/intercept.c`
Top-level SIE intercept dispatcher for KVM/s390, with handlers for instruction intercepts, program interruptions, external interrupts, partial execution, operation exceptions, protected virtualization notifications, and some special instructions like STHYI.

Important symbols/configuration:
- `kvm_s390_get_ilen()` derives instruction length from intercept metadata, including EXECUTE cases.
- Major handlers: `handle_instruction()`, `handle_prog()`, `handle_external_interrupt()`, `handle_partial_execution()`, `handle_operexc()`, `handle_stop()`, `handle_validity()`.
- Program-interruption injection path: `inject_prog_on_prog_intercept()`, `handle_itdb()`.
- MVPG partial execution fault-in: `handle_mvpg_pei()`.
- STHYI emulation: `handle_sthyi()`.
- PV notification helpers: `handle_pv_spx()`, `handle_pv_sclp()`, `handle_pv_uvc()`, `handle_pv_notification()`.
- Main dispatcher: `kvm_handle_sie_intercept()`.

Dependencies and integration role:
- Sits above nearly all other files here: calls instruction emulators, diagnose handling, guest access helpers, fault-in helpers, debug/PER logic, PV helpers, and interrupt injection functions.
- Converts raw SIE block fields into either in-kernel emulation, guest exception injection, or userspace exit (`-EOPNOTSUPP`).

Risks:
- Return-code conventions are critical: `0` retry/continue, positive guest exceptions via injection helpers, negative values for userspace or host errors.
- Program interrupt handling must avoid endless loops; the file explicitly checks new-PSW validity and operation-exception recurrence heuristics.
- PER processing is split: normal program PER handling and ifetch-postprocessing via `should_handle_per_ifetch()`.

Study notes:
- Read `kvm_handle_sie_intercept()` first to map the control flow, then dive into the individual handlers.
- `handle_prog()` is the key place where guest-visible program exceptions are reconstructed from SIE state.
- PV intercept handling is intentionally selective; some SIGP cases fall through to normal instruction handling after a PEI attempt.
