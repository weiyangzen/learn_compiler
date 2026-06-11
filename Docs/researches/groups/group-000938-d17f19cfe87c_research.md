## `sources/bpf-next/arch/x86/kvm/mmu/page_track.c`
- Purpose: implements guest page write-tracking for KVM memslots, including KVM-internal tracking and optional external notifier users under `CONFIG_KVM_EXTERNAL_WRITE_TRACKING`.
- Important symbols: `kvm_page_track_write_tracking_enabled()` decides whether per-GFN tracking metadata is needed; `__kvm_write_track_add_gfn()` / `__kvm_write_track_remove_gfn()` bump per-page refcounts, disable/reenable large pages, and write-protect tracked GFNs; `kvm_gfn_is_write_tracked()` is the fast query path; notifier paths use `kvm_page_track_register_notifier()`, `__kvm_page_track_write()`, and `kvm_page_track_delete_slot()`.
- Dependencies/integration: depends on memslot storage `slot->arch.gfn_write_track`, MMU helpers such as `kvm_mmu_gfn_disallow_lpage()`, `kvm_mmu_slot_gfn_write_protect()`, remote TLB flushes, SRCU/hlist infrastructure, and KVM locking (`mmu_lock`, `slots_lock`, `srcu`).
- Risks: refcount storage is `ushort`-bounded and guarded only by `WARN_ON_ONCE`; external enablement intentionally leaks successful per-slot allocations on partial failure until slot teardown; correctness relies on acquire/release ordering around `external_write_tracking_enabled`; TDX VMs explicitly reject external write tracking.
- Study notes: the key behavior is “tracking means force 4K granularity plus write-protect”; external users are callback-driven and lifetime-managed through `kvm_get_kvm()`/`kvm_put_kvm()` and `track_srcu`.

## `sources/bpf-next/arch/x86/kvm/mmu/page_track.h`
- Purpose: public internal header for page-tracking APIs and config-dependent stubs.
- Important symbols: declarations for memslot allocation/free, GFN add/remove helpers, `kvm_gfn_is_write_tracked()`, and `kvm_page_track_has_external_user()`. The inline `kvm_page_track_write()` first notifies external trackers, then calls `kvm_mmu_track_write()`.
- Dependencies/integration: includes `asm/kvm_page_track.h` and `linux/kvm_host.h`; this header is the linkage point between MMU fault/write emulation and optional external observers.
- Risks: build-time behavior changes materially with `CONFIG_KVM_EXTERNAL_WRITE_TRACKING`; callers must understand that many functions collapse to no-ops in the disabled configuration.
- Study notes: this file is mostly interface shaping; the most important semantic detail is the ordering inside `kvm_page_track_write()`.

## `sources/bpf-next/arch/x86/kvm/mmu/paging_tmpl.h`
- Purpose: template-expanded implementation of guest page-table walking and shadow fault handling for 32-bit paging, 64-bit paging, and EPT.
- Important symbols: per-type macro layer (`FNAME`, `guest_walker`, `PT_*`), `struct guest_walker`, `walk_addr_generic()`, `update_accessed_dirty_bits()`, `fetch()`, `page_fault()`, `gva_to_gpa()`, and `sync_spte()`.
- Dependencies/integration: heavily coupled to MMU internals, page-fault structs, reserved-bit validation, guest-memory access helpers, dirty/accessed handling, permission checks, shadow-page allocation/linking, MMIO handling, huge-page policy, and fault injection.
- Risks: correctness depends on subtle mode-specific behavior: EPT execute-only semantics, A/D emulation, nested translation via `kvm_translate_gpa()`, stale walk retries, and guest page-table writes racing with KVM’s walk/fault path. The template also mixes user accesses, fault building, and SPTE synchronization in one control flow, making regressions easy.
- Study notes: read this as three layers: per-mode macro definitions, generic page walk, then shadow-page/SPTE population. `walk_addr_generic()` is the core dataflow anchor.

## `sources/bpf-next/arch/x86/kvm/mmu/spte.c`
- Purpose: defines SPTE construction and global SPTE mask initialization for KVM shadow/TDP MMUs, including MMIO SPTE encoding and access-tracking support.
- Important symbols: global masks like `shadow_*`, `kvm_mmu_spte_module_init()`, `make_mmio_spte()`, `spte_needs_atomic_update()`, `make_spte()`, `make_small_spte()`, `make_huge_spte()`, `make_nonleaf_spte()`, `mark_spte_for_access_track()`, and mask setup helpers such as `kvm_mmu_set_ept_masks()` and `kvm_mmu_reset_all_pte_masks()`.
- Dependencies/integration: depends on host CPU capabilities, PAT/E820/MTRR-like MMIO classification, vendor hooks (`kvm_x86_ops.get_mt_mask`), dirty logging, NX hugepage mitigation, fast page faults, and the SPTE layout contract in `spte.h`.
- Risks: SPTE encoding is architecture-sensitive and bit-budget constrained; MMIO caching can be disabled by multiple safety checks; wrong mask combinations can create false MMIO hits, reserved-bit issues, or L1TF exposure. `make_spte()` also embeds many policy decisions in one function.
- Study notes: this file is the “what bits mean” implementation; pair it with `spte.h` before reading TDP mutation code.

## `sources/bpf-next/arch/x86/kvm/mmu/spte.h`
- Purpose: declares SPTE bit layout, helper predicates, and constructors used by both shadow MMU and TDP MMU code.
- Important symbols: software bits like `SPTE_MMU_PRESENT_MASK`, `SPTE_TDP_AD_*`, writable markers, MMIO generation packing, `FROZEN_SPTE`, and helpers such as `is_shadow_present_pte()`, `spte_ad_enabled()`, `is_access_track_spte()`, `check_spte_writable_invariants()`, `leaf_spte_change_needs_tlb_flush()`, and `restore_acc_track_spte()`.
- Dependencies/integration: ties generic x86 PTE bits to KVM-private software state; many helpers are consumed directly by TDP iterator/update paths and shadow page-fault handling.
- Risks: the file documents several non-obvious invariants, especially writable-state encodings and atomic-update requirements. Any new SPTE bit use must avoid overlap with A/D state, access-track saved bits, MMIO generation, and reserved-bit/L1TF mitigations.
- Study notes: this is the semantic reference for SPTE states; the long writable-state comment is essential context for later code.

## `sources/bpf-next/arch/x86/kvm/mmu/tdp_iter.c`
- Purpose: implements preorder traversal over TDP page tables.
- Important symbols: `tdp_iter_start()`, `tdp_iter_restart()`, `tdp_iter_next()`, `spte_to_child_pt()`, plus internal stepping helpers `try_step_down()`, `try_step_side()`, and `try_step_up()`.
- Dependencies/integration: depends on `struct tdp_iter` from `tdp_iter.h`, SPTE helpers from `spte.h`, and RCU-safe SPTE reads.
- Risks: iterator correctness hinges on recomputing `sptep` from `gfn|gfn_bits`, rereading SPTEs before descending, and restart behavior after yield. Bugs here would miswalk whole trees.
- Study notes: the iterator is intentionally traversal-only; mutation policy lives in `tdp_mmu.c`.

## `sources/bpf-next/arch/x86/kvm/mmu/tdp_iter.h`
- Purpose: defines the TDP iterator state plus low-level SPTE read/write helpers for RCU-protected TDP page tables.
- Important symbols: `kvm_tdp_mmu_read_spte()`, atomic and non-atomic write helpers, `kvm_tdp_mmu_spte_need_atomic_update()`, `tdp_mmu_clear_spte_bits()`, `struct tdp_iter`, and iteration macros like `for_each_tdp_pte_min_level()`.
- Dependencies/integration: builds directly on SPTE semantics from `spte.h`; all TDP walkers/updaters use these helpers to decide when atomic mutation is required.
- Risks: atomic-vs-non-atomic selection is central to avoiding lost dirty/accessed/writeable state under lockless readers and fast page faults. Misusing the iteration macros can silently traverse broader ranges or wrong minimum levels.
- Study notes: this header is effectively the concurrency contract for TDP SPTE mutation.

## `sources/bpf-next/arch/x86/kvm/mmu/tdp_mmu.c`
- Purpose: main implementation of the TDP MMU: root lifecycle, page-table allocation/free, SPTE mutation bookkeeping, mapping faults, zapping, aging, write-protection, dirty clearing, splitting/collapsing huge pages, and lockless walk support.
- Important symbols: root management (`kvm_mmu_init_tdp_mmu()`, `kvm_tdp_mmu_alloc_root()`, `kvm_tdp_mmu_put_root()`, invalidation/zap helpers), mutation core (`handle_changed_spte()`, `tdp_mmu_set_spte_atomic()`, `tdp_mmu_set_spte()`), fault path (`kvm_tdp_mmu_map()`), range operations (`kvm_tdp_mmu_unmap_gfn_range()`, `kvm_tdp_mmu_age_gfn_range()`, `kvm_tdp_mmu_wrprot_slot()`, `kvm_tdp_mmu_clear_dirty_slot()`), and huge-page maintenance (`kvm_tdp_mmu_try_split_huge_pages()`, `kvm_tdp_mmu_recover_huge_pages()`).
- Dependencies/integration: depends on RCU, MMU lock read/write yielding, iterator APIs, SPTE helpers, memslot filters, vendor external-SPTE hooks for mirrored roots, page accounting/statistics, and remote TLB flush policy.
- Risks: this file is concurrency-dense. Key hazards are frozen SPTE handling, shared vs exclusive `mmu_lock` paths, root refcount/lifetime rules, recursive page-table removal, mirrored-root external page-table synchronization, and assumptions that PFN replacement never happens without prior zap.
- Study notes: follow three threads separately: root lifecycle, SPTE state transitions, and long-running range walkers that can yield. `handle_changed_spte()` is the bookkeeping choke point.

## `sources/bpf-next/arch/x86/kvm/mmu/tdp_mmu.h`
- Purpose: TDP MMU public internal interface plus helpers for root typing and lockless walks.
- Important symbols: root-type enum, `kvm_tdp_mmu_get_root()`, root-selection helpers (`kvm_gfn_range_filter_to_root_types()`, `tdp_mmu_get_root_for_fault()`), map/zap/age/wrprot/dirty APIs, and `kvm_tdp_mmu_walk_lockless_{begin,end}()`.
- Dependencies/integration: consumers use this header to operate on TDP roots without knowing list/refcount internals; mirrored-vs-direct root selection is surfaced here.
- Risks: naming differs slightly from semantics (`alloc_root(..., bool private)` in prototype vs `mirror` usage in `.c`); callers must pass correct root filters for shared/private address spaces.
- Study notes: this file is mostly routing glue around the larger implementation in `tdp_mmu.c`.

## `sources/bpf-next/arch/x86/kvm/mtrr.c`
- Purpose: emulates guest MTRR MSR state storage, validation, and reads.
- Important symbols: `find_mtrr()`, `valid_mtrr_type()`, `kvm_mtrr_valid()`, `kvm_mtrr_set_msr()`, and `kvm_mtrr_get_msr()`.
- Dependencies/integration: uses `vcpu->arch.mtrr_state`, raw reserved GPA-bit masking via `kvm_vcpu_reserved_gpa_bits_raw()`, and x86 MTRR MSR definitions.
- Risks: validation is strict on reserved bits and allowed memory types; variable-range handling depends on correct MSR parity (`base` vs `mask`). `MSR_MTRRcap` is synthesized rather than stored.
- Study notes: this is a narrow state-emulation module; it does not compute effective memory types here, only manages guest-visible MSR contents.

## `sources/bpf-next/arch/x86/kvm/pmu.c`
- Purpose: full PMU virtualization core for x86 KVM, including host capability discovery, vendor-op dispatch, perf-backed vPMC programming, mediated PMU support, PMI delivery, event filtering, counter emulation, RDPMC/MSR handling, and guest PMU context load/put.
- Important symbols: global caps (`kvm_host_pmu`, `kvm_pmu_cap`), ops plumbing (`kvm_pmu_ops_update()`), capability init (`kvm_init_pmu_capability()`), perf overflow path, PMC lifecycle (`pmc_reprogram_counter()`, `pmc_pause_counter()`, `pmc_resume_counter()`, `pmc_write_counter()`), filter machinery (`prepare_filter_lists()`, `kvm_vm_ioctl_set_pmu_event_filter()`), vCPU PMU lifecycle (`kvm_pmu_refresh()`, `kvm_pmu_handle_event()`, `kvm_pmu_cleanup()`), and mediated PMU load/put.
- Dependencies/integration: tightly coupled to Linux perf, vendor-specific PMU ops, LAPIC PMI delivery, KVM requests (`KVM_REQ_PMU`, `KVM_REQ_PMI`), guest CPUID/MSR exposure, SRCU-protected event filters, and optional VMware backdoor pseudo-PMCs.
- Risks: reprogramming races are explicitly handled through `reprogram_pmi` bitmaps; mediated and perf-backed modes have different invariants; filter semantics are subtle because include/exclude matching is based on event select plus masked umask, not full raw config. Counter state is split between software emulation and perf accumulation, which is easy to misread.
- Study notes: separate the file into four concerns when reading: capability/ops setup, PMC perf-event lifecycle, event filtering, and guest architectural interfaces (`RDPMC`, MSRs, PMI).

## `sources/bpf-next/arch/x86/kvm/pmu.h`
- Purpose: PMU public internal header defining ops, helper macros, PMC lookup, enablement tests, and exported PMU APIs.
- Important symbols: `struct kvm_pmu_ops`, PMC iteration macros, `pmc_read_counter()`, `pmc_is_{gp,fixed,locally_enabled,globally_enabled}()`, `kvm_pmu_request_counter_reprogram()`, `reprogram_counters()`, and intercept helpers like `kvm_need_rdpmc_intercept()`.
- Dependencies/integration: bridges generic PMU code with vendor implementations and `struct kvm_pmu`/`struct kvm_pmc` state stored in `vcpu->arch`.
- Risks: comments warn that `kvm_pmc_idx_to_pmc()` is only for KVM-internal indices, not raw guest RDPMC ECX values. Helper behavior changes with mediated PMU enablement and with whether global control MSRs are exposed.
- Study notes: this header is the best place to learn KVM’s internal PMC indexing scheme before reading `pmu.c`.

## `sources/bpf-next/arch/x86/kvm/reverse_cpuid.h`
- Purpose: maps KVM/Linux x86 feature words back to concrete CPUID leaves/registers so KVM can manipulate guest CPUID bits using hardware-defined numbering.
- Important symbols: `KVM_X86_FEATURE()`, KVM-only feature defines, the `reverse_cpuid[]` lookup table, translation helpers `__feature_translate()`, `__feature_leaf()`, `__feature_bit()`, and CPUID entry helpers such as `cpuid_entry_get_reg()`, `cpuid_entry_has()`, `cpuid_entry_set()`, and `cpuid_entry_change()`.
- Dependencies/integration: depends on Linux cpufeature numbering, UAPI KVM CPUID structs, and build-time checks to reject non-hardware-defined feature words.
- Risks: only hardware-defined CPUID words are valid inputs; several Linux-defined features must be translated to KVM-defined words first. Any new scattered feature needs both a define and translation entry.
- Study notes: the core idea is “feature bit number alone is meaningless unless mapped back to `(leaf, subleaf, reg)`”; the build assertions enforce that contract.

## `sources/bpf-next/arch/x86/kvm/smm.c`
- Purpose: implements SMM entry/exit state save/restore, including SMRAM layout validation, vCPU mode transitions, and RSM restoration logic for 32-bit and 64-bit guests.
- Important symbols: compile-time/boot-time offset checks via `check_smram_offsets()`, state savers `enter_smm_save_state_{32,64}()`, `enter_smm()`, `kvm_smm_changed()`, `process_smi()`, restoration helpers `rsm_load_state_{32,64}()`, `rsm_enter_protected_mode()`, and `emulator_leave_smm()`.
- Dependencies/integration: depends on segment/register accessors, vendor hooks (`enter_smm`, `leave_smm`, interrupt shadow, NMI mask, descriptor table getters/setters), SMRAM structs from `smm.h`, MMU context reset, and guest capabilities like long mode and shadow stack.
- Risks: SMM transitions touch nearly every architectural state component. The 64-bit exit path has delicate ordering for `CR0/CR4/EFER`; comments explicitly note flawed interaction with nested guest mode on RSM. Failures often escalate to VM death or unhandleable emulation.
- Study notes: treat entry and exit as mirror images with mode-staging in between. The offset checker is important because the SMRAM image is an ABI.

## `sources/bpf-next/arch/x86/kvm/smm.h`
- Purpose: defines KVM’s emulated 32-bit and 64-bit SMRAM save-state layouts and the public SMM helper APIs.
- Important symbols: `struct kvm_smm_seg_state_{32,64}`, `struct kvm_smram_state_{32,64}`, `union kvm_smram`, and inline helpers `kvm_inject_smi()` and `is_smm()`.
- Dependencies/integration: layout definitions are consumed directly by `smm.c`; `kvm_inject_smi()` depends on `has_emulated_msr(..., MSR_IA32_SMBASE)` and queues `KVM_REQ_SMI`.
- Risks: these packed structs are effectively ABI data formats written to guest SMRAM; field order and size are critical. The 64-bit layout includes AMD/SVM-specific fields that KVM mostly preserves rather than fully implements.
- Study notes: read this together with the offset assertions in `smm.c`; the comments explain which fields are implemented, ignored, or architecture-specific.
