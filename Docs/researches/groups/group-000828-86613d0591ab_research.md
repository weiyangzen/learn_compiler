## `sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu_radix.c`
Implements the radix-MMU side of Book3S HV KVM: guest memory copy helpers, guest radix-tree walking/translation, second-stage page-table population and teardown, radix page-fault handling, dirty/age tracking, and a debugfs dump of the shadow radix page tables.

- Important symbols/configuration:
  - `p9_supported_radix_bits` defines supported radix geometry.
  - `__kvmhv_copy_tofrom_guest_radix()` and wrappers handle guest virtual accesses, with separate pseries hypercall fallback and direct quadrant-based access on bare metal.
  - `kvmppc_mmu_walk_radix_tree()`, `kvmppc_mmu_radix_translate_table()`, and `kvmppc_mmu_radix_xlate()` decode guest radix trees and permissions.
  - `kvmppc_create_pte()` is the core shadow page-table insertion path, including large-page replacement/demotion logic.
  - `kvmppc_book3s_instantiate_page()` and `kvmppc_book3s_radix_page_fault()` connect host faulted PFNs to guest-visible radix mappings.
  - `kvmppc_radix_flush_memslot()`, `kvmppc_hv_get_dirty_log_radix()`, `kvm_age_radix()`, `kvm_test_age_radix()` implement memslot maintenance and dirty/reference accounting.
  - `kvmhv_get_rmmu_info()` reports supported radix geometries/page-size encodings to userspace.
- Dependencies:
  - PowerPC radix MMU helpers (`radix__*`, `mmu_psize_defs`, page-table alloc/free helpers).
  - KVM core APIs (`kvm_read_guest`, memslots, SRCU, dirty logging).
  - Firmware/pseries hooks (`plpar_hcall_norets`, `pseries_rpt_invalidate`, feature flags).
  - Nested/secure guest hooks (`kvmhv_*nest*`, ultravisor/uvmem helpers).
- Integration role:
  - This is the radix backend consumed by the HV core in `book3s_hv.c` for MMU setup, page faults, memslot flushes, and debugfs.
  - It also serves nested-radix cases by maintaining reverse mappings and LPID-aware invalidation.
- Risks:
  - Concurrency is intricate: lockless reads, `mmu_lock`, SRCU, and retry-on-`mmu_invalidate_seq` all interact.
  - `kvmppc_create_pte()` has many race paths around large-page collapse/split and returns `-EAGAIN` deliberately.
  - Guest copy helpers return “bytes not copied”; callers must treat partial copies carefully.
  - Dirty/reference-bit clearing sometimes notes missing TLB flushes inline (`XXX need to flush tlb here?`).
- Study notes:
  - Separate the file mentally into four blocks: guest radix translation, host shadow radix maintenance, fault/dirty handling, and observability/debugfs.
  - The secure-guest branches short-circuit normal shadow-page-table behavior in several paths.

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_slb.S`
Defines the low-level SLB load/restore macros used on guest entry and exit for 64-bit Book3S segment-based MMU guests.

- Important symbols/configuration:
  - `LOAD_GUEST_SEGMENTS` flushes host SLB state and rebuilds guest SLB entries from the shadow vCPU save area.
  - `LOAD_HOST_SEGMENTS` clears guest SLB state and restores bolted host entries from the PACA SLB shadow.
  - `SHADOW_SLB_ENTRY_LEN`, `OFFSET_ESID()`, `OFFSET_VSID()` encode shadow layout.
  - `BEGIN_FW_FTR_SECTION ... FW_FEATURE_LPAR` updates the firmware-visible SLB shadow size when running under pseries firmware conventions.
- Dependencies:
  - PACA layout (`PACA_SLBSHADOWPTR`), shadow-vCPU layout (`SVCPU_*`), SLB instructions (`slbmte`, `slbia`), and firmware feature patching.
- Integration role:
  - These are assembly building blocks for Book3S guest/host transitions; they are not standalone control flow.
- Risks:
  - Correctness depends on strict calling conventions documented in the macro comments.
  - A bad shadow SLB entry is only filtered by `SLB_ESID_V`; otherwise the code blindly installs it.
- Study notes:
  - Read this as entry/exit symmetry: guest load path rebuilds the entire guest SLB; host load path restores only bolted entries.

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_vio.c`
Implements sPAPR virtual I/O TCE management for Book3S KVM: userspace-created TCE tables, IOMMU-group attachment, and the `H_*TCE*` hypercalls used by guests.

- Important symbols/configuration:
  - `kvm_vm_ioctl_create_spapr_tce()` creates a TCE table object exposed as an anon-inode fd and mmap-able sparse page array.
  - `kvm_spapr_tce_attach_iommu_group()` / `kvm_spapr_tce_release_iommu_group()` bind host IOMMU tables to a guest LIOBN.
  - `kvmppc_tce_validate()` verifies that guest TCEs resolve to valid userspace-backed mappings before installation.
  - `kvmppc_h_put_tce()`, `kvmppc_h_put_tce_indirect()`, `kvmppc_h_stuff_tce()`, `kvmppc_h_get_tce()` implement guest hypercalls.
  - `kvmppc_tce_iommu_map()` / `_unmap()` synchronize guest TCE state into attached host IOMMU tables.
- Dependencies:
  - Linux IOMMU/table-group APIs, `mm_iommu_*` userspace-to-HPA translation helpers, RCU/kref/list APIs, KVM memslot lookup.
- Integration role:
  - `book3s_hv.c` dispatches the TCE hypercalls to this file when `CONFIG_SPAPR_TCE_IOMMU` is enabled.
  - This is the bridge between guest DMA windows and host IOMMU programming.
- Risks:
  - Multiple lifetimes overlap: guest table fd lifetime, attached IOMMU table references, and RCU-delayed teardown.
  - `H_PUT_TCE_INDIRECT` validates then rereads userspace TCEs; the file comments explain why this is safe but failure modes can become messy.
  - `kvmppc_tce_put()` silently drops writes if backing-page allocation fails after a nonzero TCE needs storage.
- Study notes:
  - Separate “emulated table storage” from “host IOMMU mirroring”; both are updated on successful TCE operations, but by different helpers.

## `sources/bpf-next/arch/powerpc/kvm/book3s_emulate.c`
Contains Book3S instruction/SPR emulation used primarily for PR-style virtualization: privileged op emulation, BAT register handling, transactional-memory corner cases, and alignment-fault helpers.

- Important symbols/configuration:
  - Opcode/XOP constants drive the decoder in `kvmppc_core_emulate_op_pr()`.
  - `spr_allowed()` enforces privilege policy, with extra restrictions for PAPR VMs and problem-state guests.
  - `kvmppc_core_emulate_op_pr()` handles `rfi[d]`, `mf/msr`, segment-register ops, TLB invalidations, SLB operations, fake `sc 1`, `dcbz`, and TM instructions under `CONFIG_PPC_TRANSACTIONAL_MEM`.
  - `kvmppc_core_emulate_mtspr_pr()` / `_mfspr_pr()` virtualize a large SPR subset, including BATs, HIDs, GQRs, FSCR/BESCR/EBB, and TM SPRs.
  - `kvmppc_set_bat()` and `kvmppc_find_bat()` manage BAT decode/storage.
- Dependencies:
  - vCPU MMU callback table (`vcpu->arch.mmu.*`), Book3S register helpers, transactional-memory host helpers, and paired-single emulation fallback.
- Integration role:
  - This is the software fallback path when a guest traps on privileged instructions in PR mode or when certain hardware features must be virtualized in software.
- Risks:
  - Many paths depend on exact MSR/TM state transitions; TM emulation is especially stateful.
  - Invalid SPR access handling intentionally queues different program interrupts depending on SPR number class and privilege.
  - `DCBZ` emulation can synthesize storage faults instead of completing the store.
- Study notes:
  - The file is decoder-heavy; follow it by instruction class first, then SPR read/write helpers.
  - HV mode deliberately does not use this logic; see the no-op emulation stubs in `book3s_hv.c`.

## `sources/bpf-next/arch/powerpc/kvm/book3s_exports.c`
A minimal export file that exposes Book3S trampoline entry symbols to other kernel code depending on which KVM backends are compiled.

- Important symbols/configuration:
  - `EXPORT_SYMBOL_GPL(kvmppc_hv_entry_trampoline)` under `CONFIG_KVM_BOOK3S_HV_POSSIBLE`.
  - `EXPORT_SYMBOL_GPL(kvmppc_entry_trampoline)` under `CONFIG_KVM_BOOK3S_PR_POSSIBLE`.
- Dependencies:
  - Purely build/config driven by Book3S KVM config options.
- Integration role:
  - Makes assembly entry trampolines link-visible across compilation units/modules.
- Risks:
  - No runtime logic here; the only real coupling is config-symbol correctness.
- Study notes:
  - This file is a visibility shim, not behavior.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv.c`
This is the main Book3S hypervisor-mode KVM backend. It owns VM/vCPU lifecycle, vcore scheduling, guest entry/exit, hypercall dispatch, MMU mode management (HPT vs radix), nested virtualization hooks, secure-guest hooks, debugfs, and the `kvmppc_ops` registration for HV execution.

- Important symbols/configuration:
  - Module parameters shape runtime policy: `dynamic_mt_modes`, `target_smt_mode`, `one_vm_per_core`, `nested`, and XICS-related knobs.
  - `kvmppc_pseries_do_hcall()` is the central PAPR hypercall dispatcher, including VPA, TCE, XICS, nested, radix invalidation, and secure-guest calls.
  - `kvmppc_handle_exit_hv()` and `kvmppc_handle_nested_exit()` translate trap reasons into resume, reinjection, page-fault, passthrough, or userspace exits.
  - `kvmhv_run_single_vcpu()` is the POWER9+ single-vcpu path; `kvmppc_run_vcpu()` / `kvmppc_run_core()` implement older vcore-style co-scheduling.
  - `kvmppc_update_vpas()`, `do_h_register_vpa()`, and related helpers manage pinned guest VPA/DTL/SLB-shadow buffers.
  - `kvmhv_configure_mmu()`, `kvmppc_switch_mmu_to_radix()`, `kvmppc_switch_mmu_to_hpt()`, and `kvmppc_setup_partition_table()` own MMU-mode transitions and LPCR/process-table state.
  - `kvm_ops_hv` wires all HV callbacks into the generic KVM core.
  - `kvmppc_book3s_init_hv()` / `_exit_hv()` are module init/exit.
- Dependencies:
  - Very broad: KVM core, PowerPC trap/MSR/LPCR helpers, radix/HPT MMU backends, nested guest support, XICS/XIVE interrupt models, pseries hypercalls, ultravisor/secure guest code, perf/PMU helpers, debugfs, SRCU/RCU/rcuwait, CPU topology helpers.
- Integration role:
  - This file is the coordinator for the other Book3S HV pieces. `book3s_64_mmu_radix.c` plugs in as the radix MMU backend, `book3s_64_vio.c` supplies TCE hypercalls, and the exported ops here are what generic KVM uses to run a Book3S HV VM.
- Risks:
  - Concurrency is the main hazard: `mmu_ready`, `vcpus_running`, vcore state machines, preemption accounting, rcuwait wakeups, and TLB-flush signaling all rely on subtle ordering/barrier assumptions.
  - There are sharply different execution models for pre-POWER9 multi-threaded vcores versus POWER9+ single-vcpu execution.
  - Nested-v1, nested-v2, bare metal, and pseries paths diverge materially; reading one path does not generalize to the others.
  - Secure-guest teardown (`kvmhv_svm_off`) and MMU-mode switching both require “no vcpus running” style sequencing and can return busy.
- Study notes:
  - A useful reading order is: lifecycle/init, VPA registration, hcall dispatch, guest-entry paths, exit handling, then MMU configuration.
  - Track the meaning of return codes/macros like `RESUME_GUEST`, `RESUME_PAGE_FAULT`, and `RESUME_PASSTHROUGH`; they are the file’s control-flow spine.
  - LPCR filtering and per-vcore LPCR propagation are central to understanding how guest execution mode is constrained.
