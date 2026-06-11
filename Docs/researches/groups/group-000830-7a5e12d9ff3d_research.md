## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_rmhandlers.S`
- Purpose: core real-mode Book3S HV KVM entry/exit path. It switches host threads into guest partition context, handles interrupts/exits before relocation is restored, and returns either to guest or to host highmem handlers.
- Important symbols/config: `kvmppc_hv_entry_trampoline`, `kvmppc_hv_entry`, `kvmppc_interrupt_hv`, `kvmppc_check_wake_reason`, `hcall_real_table`, `kvmppc_h_set_dabr/_xdabr`, PMU helpers, FP helpers, TM helpers. Heavy feature gating via `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_KVM_BOOK3S_HV_P8_TIMING`, `CONFIG_KVM_XICS`, `CPU_FTR_ARCH_207S`, `CPU_FTR_ARCH_300`, `CPU_FTR_TM`.
- Dependencies/integration: relies on PACA/HSTATE/VCPU/VCORE offsets from asm headers and calls many C helpers (`kvmhv_commence_exit`, `kvmppc_hpte_hv_fault`, `kvmppc_read_intr`, `kvmppc_realmode_machine_check`, `kvmppc_realmode_hmi_handler`, XICS real-mode handlers). It is the lowest-level glue between per-vcpu state in memory and architectural SPR state.
- Risks: extremely ordering-sensitive; many `sync/isync/lwsync`, LPID/SDR1/TB/LPCR transitions, and shared-thread coordination (`VCORE_ENTRY_EXIT`, `VCORE_IN_GUEST`, `VCORE_NAPPING_THREADS`). Bugs here are likely silent corruption or hard hangs rather than clean failures.
- Study notes: follow three flows separately: host->guest entry, interrupt/exit path via `kvmppc_interrupt_hv`, and nap/cede wakeup logic. The real-mode hypercall fast path is table-driven and only handles a narrow whitelist.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_tm.c`
- Purpose: POWER9 TM softpatch emulation after a host interrupt captured a TM-related guest instruction into `vcpu->arch.emul_inst`.
- Important symbols/config: `emulate_tx_failure()` reconstructs `TEXASR/TFIAR`; `kvmhv_p9_tm_emulation()` handles `RFID`, `RFEBB`, `MTMSRD`, `TSR`, `TRECLAIM`, and `TRECHKPT`. It rewinds `nip` first because softpatch delivers the next-IP.
- Dependencies/integration: consumes and mutates Book3S vcpu TM state (`shregs.msr`, `texasr`, `tfiar`, `hfscr`, `fscr`, checkpoint helpers) and returns either `RESUME_GUEST` or `-1` to force host interrupt-handler reentry.
- Risks: correctness depends on subtle MSR/TM state transitions and on matching ISA oddities such as “ignore bit 31” invalid forms. Facility-unavailable paths deliberately split between host-level H_FAC_UNAVAIL and guest-visible FAC_UNAVAIL.
- Study notes: compare each case against the corresponding architectural state transition: suspended->transactional (`RFID`, `RFEBB`, `MTMSRD`, `TSR/tresume`) versus transactional/suspended->nontransactional (`TRECLAIM`, `TRECHKPT`).

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_tm_builtin.c`
- Purpose: early TM emulation for the special case where the guest is still in real suspend state and KVM wants to get back to guest without dooming the transaction.
- Important symbols/config: `kvmhv_p9_tm_emulation_early()` handles only a subset (`RFID`, `RFEBB`, `MTMSRD`, `TSR`) and returns boolean success/fallback; `kvmhv_emulate_tm_rollback()` restores checkpointed state and sets CR0 for rollback semantics.
- Dependencies/integration: directly reads/writes live SPRs (`FSCR`, `BESCR`, `EBBRR`) plus vcpu TM state, so callers must already have established the “real suspend mode, not fake suspend” precondition.
- Risks: intentionally narrow; unsupported instructions return 0 rather than partial emulation. Because it mixes architectural state from hardware SPRs and saved vcpu state, wrong call context would mis-sync guest TM state.
- Study notes: this is the “fast safe subset” complement to `book3s_hv_tm.c`; the fallback path is the full emulation/rollback machinery.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_uvmem.c`
- Purpose: secure-memory management for Ultravisor-backed secure guests. It tracks guest GFNs as normal/shared/secure and migrates pages between normal RAM and device-private “secure-page shadow” memory.
- Important symbols/config: per-GFN flags `KVMPPC_GFN_UVMEM_PFN`, `KVMPPC_GFN_MEM_PFN`, `KVMPPC_GFN_SHARED`; per-slot tracking in `struct kvmppc_uvmem_slot`; device-page private metadata in `struct kvmppc_uvmem_page_pvt`; user-visible entry points `kvmppc_h_svm_init_start/done/abort`, `kvmppc_h_svm_page_in/out`. The code assumes `PAGE_SHIFT` granularity only.
- Dependencies/integration: tied to KVM memslots, `migrate_vma_*`, `dev_pagemap`, UV APIs (`uv_register_mem_slot`, `uv_page_in`, `uv_page_out`, `uv_svm_terminate`), MM/VMA walking, and a global secure-memory bitmap/pool initialized by `kvmppc_uvmem_init()`.
- Risks: locking order is critical (`srcu` -> `mmap_lock` -> `uvmem_lock`), and the 64K-only assumption is baked into control flow. Visible bug risk: the rollback loop in `kvmppc_h_svm_init_start()` calls `__kvmppc_uvmem_memslot_delete(kvm, memslot)` inside iteration over `m`, which looks like it deletes the wrong slot during partial failure cleanup.
- Study notes: separate the control plane (VM state transition, memslot registration) from the data plane (page-in/page-out migration). `migrate_to_ram` and `folio_free` are the key device-private hooks.

## `sources/bpf-next/arch/powerpc/kvm/book3s_interrupts.S`
- Purpose: PR-KVM highmem wrapper around guest entry/exit for `__kvmppc_vcpu_run`. It saves host nonvolatile state, copies guest live state into the shadow-vcpu area for real-mode code, then loops on exit handling.
- Important symbols/config: `__kvmppc_vcpu_run`, `kvm_start_entry`, `kvm_start_lightweight`, `kvm_loop_lightweight`, `kvm_loop_heavyweight`; macros depend on `CONFIG_PPC_BOOK3S_64/32` and ELF ABI v2 naming.
- Dependencies/integration: calls `kvmppc_copy_to_svcpu`, `kvmppc_entry_trampoline`, `kvmppc_copy_from_svcpu`, and finally `kvmppc_handle_exit_pr`. On 64-bit it also manages guest-visible `SPRG3` and the dcbz32 restore flag in PACA/HSTATE.
- Risks: state is split across stack frame, vcpu, and shadow-vcpu; mismatches between “lightweight” and “heavyweight” loop reentry paths would be hard to diagnose. Endianness-sensitive `SPRG3` shared-page access is easy to misread.
- Study notes: this file is the bridge between C `vcpu_run` and the lowmem real-mode trampoline; it is short, but every saved register feeds later assembly.

## `sources/bpf-next/arch/powerpc/kvm/book3s_mmu_hpte.c`
- Purpose: software cache and invalidation index for PR-mode HPTE-backed shadow mappings.
- Important symbols/config: hash helpers for EA/VP variants, `kvmppc_mmu_hpte_cache_map()`, `invalidate_pte()`, flush entry points (`kvmppc_mmu_pte_flush`, `_vflush`, `_pflush`), and slab cache lifecycle `kvmppc_mmu_hpte_sysinit/sysexit`.
- Dependencies/integration: each `struct hpte_cache` is inserted into multiple RCU hlist indices owned by `struct kvmppc_vcpu_book3s`; invalidation delegates to `kvmppc_mmu_invalidate_pte()`. 64-bit builds add the 64K VP hash.
- Risks: multi-index membership means every invalidate must delete from all lists consistently. It mixes RCU traversal with spinlocked mutation and deferred `kfree_rcu`, so double-invalidate or stale unhashed state would be dangerous.
- Study notes: the cache limit `HPTEG_CACHE_NUM` triggers full flush rather than eviction. This is a lookup/invalidation accelerator, not the guest-visible HPT implementation itself.

## `sources/bpf-next/arch/powerpc/kvm/book3s_paired_singles.c`
- Purpose: software emulation for paired-single/Gekko-era floating-point behavior, plus related scalar FPR load/store cases used when native execution is unavailable or intentionally trapped.
- Important symbols/config: instruction opcode tables, `kvmppc_inst_is_paired_single()`, load/store helpers for FPR and PSQ forms, generic PS arithmetic helpers (`kvmppc_ps_one_in/two_in/three_in`), and the dispatcher `kvmppc_emulate_paired_single()`. Controlled by guest `BOOK3S_HFLAG_PAIRED_SINGLE`.
- Dependencies/integration: depends on memory/MMIO helpers (`kvmppc_ld/st`, `kvmppc_handle_load/store`), floating-point conversion helpers (`kvm_cvt_fd/df`), and many software FP ops (`fps_*`, `fpd_*`). It manipulates both `FPR` and `qpr[]` shadow state.
- Risks: some instruction classes are explicitly unimplemented (`CMP*`, pieces of FPSCR control), `RC` handling is mostly `WARN_ON`, and PSQ quantization selector `i` is parsed but not used in the load/store helpers shown here.
- Study notes: distinguish between “paired-single register model” (`FPR` high lane + `qpr` low lane) and true scalar FP ops reused here. Memory faults are converted into guest DSI injection rather than host faults.

## `sources/bpf-next/arch/powerpc/kvm/book3s_pr.c`
- Purpose: main implementation of Book3S PR KVM, where the guest runs in problem state rather than hypervisor mode.
- Important symbols/config: vcpu lifecycle (`kvmppc_core_vcpu_create_pr`, `kvmppc_vcpu_run_pr`, `kvmppc_core_vcpu_load_pr/put_pr`), shadow-vcpu sync (`kvmppc_copy_to_svcpu`, `kvmppc_copy_from_svcpu`), exit handling (`kvmppc_handle_exit_pr`), MMU fault path, lazy ext/facility handling, TM save/restore, and the `kvm_ops_pr` table. Many paths are gated by `CONFIG_PPC_BOOK3S_64`, `CONFIG_PPC_TRANSACTIONAL_MEM`, and CPU feature bits.
- Dependencies/integration: central coordinator for PR assembly stubs, Book3S MMU backends, RTAS/PAPR handlers, tracepoints, facility emulation, and KVM core request/memslot hooks. It sets architectural policy such as unsupported radix-on-P9 host mode and shadow MSR composition.
- Risks: very stateful. Shadow MSR, split-real PC fixups, lazy FP/VMX/VSX ownership, TM state, magic-page mappings, and software shadow page tables all interact; a missed sync often manifests as wrong guest architectural state rather than an immediate crash.
- Study notes: the highest-value reading path is `kvmppc_vcpu_run_pr()` -> assembly run loop -> `kvmppc_handle_exit_pr()`. The page-fault path in `kvmppc_handle_pagefault()` explains most PR MMU behavior.

## `sources/bpf-next/arch/powerpc/kvm/book3s_pr_papr.c`
- Purpose: PR-mode implementation of selected PAPR hypercalls, especially guest HPT manipulation against the userspace-provided hash page table.
- Important symbols/config: `get_pteg_addr()`, `kvmppc_h_pr_enter/remove/bulk_remove/protect`, logical CI helpers, TCE helpers, XICS dispatcher, `kvmppc_h_pr()` main switch, `kvmppc_hcall_impl_pr()`, and the default enabled-hcall list. `CONFIG_SPAPR_TCE_IOMMU` and `CONFIG_KVM_XICS` control major subsets.
- Dependencies/integration: uses `copy_from_user/copy_to_user` directly against the guest HPT backing memory, serializes with `kvm->arch.hpt_mutex`, and invokes MMU `tlbie` after destructive HPT operations. RTAS is handled separately and intentionally not enabled by default.
- Risks: correctness relies on userspace supplying a coherent HPT and on guest hypercall arguments being sane. Bulk-remove encodes status back into GPRs per PAPR protocol; partial progress and H_FUNCTION failures are possible.
- Study notes: this is not generic hcall infrastructure; it is the PR-specific fast path for hcalls that can be satisfied inside the kernel instead of exiting to userspace.

## `sources/bpf-next/arch/powerpc/kvm/book3s_rmhandlers.S`
- Purpose: low-physical-memory real-mode trampolines for PR KVM. It is the first code reached after guest exceptions when relocation is off.
- Important symbols/config: 32-bit `INTERRUPT_TRAMPOLINE` instances, `kvmppc_handler_skip_ins`, `kvmppc_entry_trampoline`, and the inclusion of `book3s_segment.S` for the heavy entry/exit logic. 32-bit and 64-bit builds diverge sharply.
- Dependencies/integration: uses PACA/shadow-vcpu state to decide whether an interrupt came from a KVM guest or ordinary Linux context, then hands control to `kvmppc_handler_trampoline_enter/exit`.
- Risks: the guest/non-guest discrimination path is minimal and entirely register/offset based. `KVM_GUEST_MODE_SKIP` is used to safely step over faulting loads during emulation support; mishandling that state would corrupt instruction restart.
- Study notes: treat this as the outer shell; most architectural save/restore work actually lives in `book3s_segment.S`.

## `sources/bpf-next/arch/powerpc/kvm/book3s_rtas.c`
- Purpose: RTAS token registration and in-kernel dispatch for a small set of RTAS calls, mainly interrupt-controller operations.
- Important symbols/config: per-VM token registry (`struct rtas_token_definition`), static handler table for `ibm,set-xive`, `ibm,get-xive`, `ibm,int-off`, `ibm,int-on`, ioctl entry `kvm_vm_ioctl_rtas_define_token()`, and runtime dispatcher `kvmppc_rtas_hcall()`. Most functionality is conditional on `CONFIG_KVM_XICS`.
- Dependencies/integration: bridges guest RTAS argument blocks in guest memory to KVM XICS/XIVE helpers, under `kvm->arch.rtas_token_lock`. It reads/writes the guest RTAS argument struct with `kvm_read_guest`/`kvm_write_guest`.
- Risks: malformed `nargs/nret` or bogus guest pointers are treated as fatal-to-userspace errors because KVM cannot safely return failure into the guest RTAS buffer. Token matching is name-based and bounded by the fixed ioctl struct name size.
- Study notes: RTAS token definition is separate from hcall enablement. The actual RTAS hcall path only works if userspace first maps the token name to a numeric token.

## `sources/bpf-next/arch/powerpc/kvm/book3s_segment.S`
- Purpose: PR-KVM real-mode guest entry/exit implementation after the outer trampoline, including segment/SLB setup, guest register restoration, and guest state save on exit.
- Important symbols/config: `kvmppc_handler_trampoline_enter`, `kvmppc_interrupt_pr`, `kvmppc_handler_trampoline_exit`; platform-specific segment helpers come from `book3s_64_slb.S` or `book3s_32_sr.S`. Uses `USE_QUICK_LAST_INST` to fetch the trapping instruction by temporarily enabling DR.
- Dependencies/integration: operates on `SVCPU_*` shadow-vcpu fields plus PACA/HSTATE fields, restores host MSR/FSCR/HID5 on exit, and can tail back through real Linux interrupt handlers for external/decrementer/perf/doorbell cases.
- Risks: the “quick last instruction” fetch deliberately toggles MSR.DR in real mode and relies on `KVM_GUEST_MODE_SKIP` to survive nested faults. 64-bit feature-gated FSCR and HID5 handling adds more architectural state to keep synchronized.
- Study notes: this file is the actual save/restore heart of PR guest execution. Read it together with `book3s_interrupts.S` and `book3s_rmhandlers.S` to understand full control transfer.
