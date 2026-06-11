## `sources/bpf-next/arch/powerpc/kvm/book3s_hv.h`
- Purpose: shared HV KVM Book3S header for POWER9-era guest state save/restore, PMU switching, timing hooks, and nestedv2-aware register accessors.
- Important symbols/configuration: `struct p9_host_os_sprs` holds host privileged SPR snapshots; `nesting_enabled()` gates nested PMU workaround behavior on `nested_enable && kvm_is_radix(kvm)`; `CONFIG_KVM_BOOK3S_HV_P9_TIMING` turns `accumulate_time/start_timing/end_timing` into real accounting instead of no-ops.
- Accessor design: `__kvmppc_set_msr_hv()` and the `KVMPPC_BOOK3S_HV_VCPU_ACCESSOR*` macros centralize `vcpu->arch` register reads/writes and immediately mark/reload guest-state IDs via `kvmhv_nestedv2_mark_dirty()` / `kvmhv_nestedv2_cached_reload()`.
- Dependencies/integration: tightly coupled to `struct kvm_vcpu`, `struct kvm`, `guest-state-buffer.h`, and nestedv2 GSID numbering; users in later files rely on these helpers to keep L1 shadow state coherent with L0.
- Risks/study notes: direct field writes outside these helpers can bypass nestedv2 dirty tracking; array accessors warn on failed cached reload for per-index GSIDs, so mismatched GSID/index mappings would silently corrupt synchronization.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_builtin.c`
- Purpose: built-in HV-mode support code for memory reservation, real-mode hypercalls, interrupt/IPI routing, MSR sanitization, guest interrupt injection, and per-CPU TLB flush handling.
- Important symbols/configuration: `kvm_cma_resv_ratio` early param reserves CMA memory for hash page tables; `hv_vm_count` tracks active HV VMs under `cpus_read_lock()`; `kvmppc_set_msr_hv()` forces `MSR_ME` on, `MSR_HV` off, and fixes illegal TS combinations.
- Dependencies: Linux CMA/memblock/CPU feature APIs, OPAL/XICS/XIVE, per-CPU `local_paca`, and KVM vcore state (`entry_exit_map`, `need_tlb_flush`, pending exceptions).
- Integration role: bridges low-level real-mode/host facilities with higher-level guest execution. `kvmhv_commence_exit()` coordinates vcore-wide exits; `kvmppc_read_intr()` classifies external interrupts before guest entry/exit code decides whether to stay in real mode or bounce to host.
- Risks: many paths depend on exact memory ordering (`smp_mb`, `READ_ONCE`, `cmpxchg`) and CPU feature branches; mistakes here can strand sibling threads in guest mode or lose interrupt state. `flush_guest_tlb()` is hash-only here; radix-specific flushing is elsewhere.
- Study notes: read together with `book3s_hv_p9_entry.c` for entry/exit sequencing and with `book3s_hv_rm_xics.c` for passthrough/XICS return values (`1`, `2`, `-1`, `-2`).

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_hmi.c`
- Purpose: minimal HMI coordination helpers for pre-POWER9 split-subcore handling.
- Important symbols: `wait_for_subcore_guest_exit()` spins until all sibling subcores report `in_guest[] == 0`; `wait_for_tb_resync()` spins on `CORE_TB_RESYNC_REQ_BIT`.
- Dependencies: `local_paca->sibling_subcore_state`, `MAX_SUBCORE_PER_CORE`, and `cpu_relax()`.
- Integration role: called from RAS/HMI paths to ensure TB resync and guest exit coordination happen before OPAL or host code mutates shared timebase state.
- Risks/study notes: both functions are pure busy-waits with no timeout; correctness depends entirely on `sibling_subcore_state` being initialized and maintained elsewhere. POWER9+ intentionally bypasses this path.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_interrupts.S`
- Purpose: assembly guest entry/exit stub in vmalloc/module memory plus host PMU save helper used before partition switch.
- Important symbols: `__kvmppc_vcore_entry` saves host stack/LR/NVGPRs/CR/DSCR/DABR, snapshots PMU via `kvmhv_save_host_pmu`, programs HDEC from DEC, and branches into `kvmppc_hv_entry_trampoline`; return path restores host non-volatile state and returns to C.
- Dependencies: PACA/HSTATE offsets, SPR definitions, feature fixups (`CPU_FTR_ARCH_207S`), and C trampoline/handlers elsewhere.
- Integration role: this is the first/last code around guest execution in module text, so it preserves host context the C path in `book3s_hv_p9_entry.c` assumes is intact.
- Risks: assembly save/restore layout must stay aligned with stack frame and PACA offset definitions; PMU freeze ordering and POWER8 PMAE workaround are architecture-specific and fragile.
- Study notes: `kvmhv_save_host_pmu` only stores PMU state if `PACA_PMCINUSE` is set, so later PMU restore code must tolerate “host not using PMU” cases.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_nested.c`
- Purpose: nested-HV support for classic nested guests: state marshaling, `H_ENTER_NESTED`, nested partition-table management, nested TLB invalidation emulation, shadow page-table/rmap lifecycle, and nested page fault resolution.
- Important symbols/configuration: `kvmhv_enter_nested_guest()` is the core L1→L2 transition; `nested_capabilities`, `kvmhv_nested_init()/exit()` select nestedv2 capability mode or fall back to partition-table-based nestedv1; `struct kvm_nested_guest` instances are tracked in `kvm->arch.kvm_nested_guest_idr`.
- Dependencies: PAPR hcalls (`plpar_*`), radix MMU walkers, guest memory read/write helpers, SRCU and `mmu_lock`, PATB/process table formats, and KVM memslot rmaps.
- Integration role: translates L1-visible LPIDs/PTCRs into L0 shadow LPIDs/page tables, preserves/filters HV-visible registers, and maps nested guest GPA faults into shadow PTEs backed by the L1 guest’s real mappings.
- Risks: very stateful save/restore path around `tb_offset`, `dec_expires`, transaction state, and doorbells; reference counting plus IDR preallocation/removal must not race with fault/TLB paths; shadow rmap lists deliberately keep stale entries until cleanup opportunities.
- Study notes: the page-fault path is the densest part. Follow `kvmhv_translate_addr_nested()` → `__kvmhv_nested_page_fault()` → `kvmppc_create_pte()` to understand how L2 GPA ends up mapped through L1 real memory into L0 host memory.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_nestedv2.c`
- Purpose: nestedv2 transport layer that serializes/deserializes KVM guest state to/from the L0 hypervisor using guest-state buffers and PAPR guest-create/run APIs.
- Important symbols/configuration: `__kvmhv_is_nestedv2` static key enables the mode; `config_msg_ops` negotiates run-buffer sizes; `vcpu_message_ops` maps many `KVMPPC_GSID_*` elements to `vcpu->arch` and `vcore` fields; `kvmhv_nestedv2_mark_dirty/cached_reload/flush_vcpu/parse_output` provide the sync protocol.
- Dependencies: `guest-state-buffer.h` APIs (`gsb`, `gsm`, parser/bitmap helpers), PAPR `plpar_guest_create_vcpu`, GSID enums/flags, and the accessor macros from `book3s_hv.h`.
- Integration role: replaces ad hoc nested state sharing with a typed state-buffer protocol. Dirty tracking from accessors determines what the L1 host must push before `H_GUEST_RUN_VCPU`; parse/reload paths pull back changed state from L0.
- Risks: correctness depends on GSID-to-field coverage and wide vs thread-local flag selection. Missing a field in `fill_info`/`refresh_info` or bypassing dirty marks causes stale state across privilege levels. Several fields are intentionally filtered or synthesized (`AMOR`, `LOGICAL_PVR`).
- Study notes: the file is mostly serialization tables. Compare `gs_msg_ops_vcpu_fill_info()` and `gs_msg_ops_vcpu_refresh_info()` as a pair; asymmetries are likely intentional and worth checking first.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_p9_entry.c`
- Purpose: POWER9 guest entry/exit engine: loads guest SPR/FP/VR state, switches MMU/TB/PMU context, enters guest, harvests trap state, then restores host context.
- Important symbols/configuration: `load_vcpu_state()/store_vcpu_state()` handle SPRs plus TM/FP/VR; `kvmhv_vcpu_entry_p9()` is the full entry/exit path; optional timing hooks use `CONFIG_KVM_BOOK3S_HV_P9_TIMING`.
- Dependencies: CPU feature checks (TM, Altivec, DAWR, radix prefetch bug, copy-paste abort), `local_paca`, nested guest info, LPCR/PID/LPID/TB SPRs, PMU helpers, and MMU switch helpers in the same file.
- Integration role: this is the central runtime path tying together host-save assembly, guest state from `book3s_hv.h`, PMU code from `book3s_hv_p9_perf.c`, nested state, TLB-flush requests, and RAS/HMI handlers.
- Risks: extremely order-sensitive. TB offset application/unapplication, `in_guest` critical section boundaries, MSR/RI/MMU transitions, PMU switches, and trap-specific early returns must stay consistent to avoid unrecoverable host corruption. Several workarounds are CPU-bug specific.
- Study notes: read in phases: host snapshot, guest load, MMU switch, guest run, trap decode, host restore. The comments around `MSR[RI]`, HDSISR canary, and TB offset explain most non-obvious sequencing.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_p9_perf.c`
- Purpose: POWER9/POWER10 PMU context switching between host and guest.
- Important symbols: `freeze_pmu()` normalizes PMU state into a safe frozen configuration; `switch_pmu_to_guest()` saves host PMU registers then restores guest PMU state if the guest VPA or `HFSCR_PM` says PMCs are in use; `switch_pmu_to_host()` performs the reverse.
- Dependencies: PMU SPRs (`PMC*`, `MMCR*`, `SIAR/SDAR/SIER*`), `lppaca->pmcregs_in_use`, pseries host hooks, `nesting_enabled()` from the header, and `vcpu->arch.hfscr_permitted`.
- Integration role: called from the POWER9 entry path immediately around guest execution so performance counters are isolated while avoiding unnecessary loads/stores when the guest says PMU state is unused.
- Risks: nested guests and old L1s rely on the `CONFIG_KVM_BOOK3S_HV_NESTED_PMU_WORKAROUND`; incorrect `pmcregs_in_use` mirroring can leak PMU state or lose counts. Architecture 3.1 adds extra MMCR/SIER state that must stay paired.
- Study notes: `HFSCR_PM` is used both as facility permission and as a demand-fault hint to lazily enable/save PMU registers.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_ras.c`
- Purpose: reliability/availability/serviceability helpers for guest machine checks and HMIs, including pre-POWER9 subcore TB resync coordination and POWER9 TB-offset-aware HMI handling.
- Important symbols: `kvmppc_realmode_machine_check()` captures and annotates `machine_check_event`; `kvmppc_p9_realmode_hmi_handler()` temporarily removes/reapplies TB offset around OPAL HMI handling; pre-P9 `kvmppc_realmode_hmi_handler()` coordinates `in_guest[]` and TB resync leadership across subcores.
- Dependencies: OPAL/HMI hooks, `local_paca`, per-vcore TB offset bookkeeping, SLB/TLB flush helpers, and machine-check event APIs.
- Integration role: invoked from the guest exit path when traps indicate MCE/HMI, translating low-level hardware recovery into KVM-visible state and preserving guest/host TB invariants.
- Risks: HMI/TB comments make clear this area is architecture-fragile. Mismanaging `tb_offset_applied` or subcore coordination can leave host and guest TB domains mixed. Recovery classification for POWER7 MC paths is intentionally conservative.
- Study notes: POWER9 and pre-POWER9 flows are substantially different; do not generalize the subcore logic to P9+.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_rm_mmu.c`
- Purpose: real-mode hash-MMU support: HPTE insertion/removal/protection/read/clear-ref/clear-mod, reverse-map maintenance, MMIO HPTE handling, real-mode page init hypercalls, and fault classification for HPTE misses/protection faults.
- Important symbols/configuration: `global_invalidates()` chooses `tlbie` vs `tlbiel`; revmap helpers (`kvmppc_add_revmap_chain`, `remove_revmap_chain`, `revmap_for_hpte`) connect HPTEs to memslot rmaps; `kvmppc_do_h_enter()` is the key HPT insert path; `kvmppc_hpte_hv_fault()` decides guest retry vs host assist vs MMIO emulation.
- Dependencies: hash MMU encodings, memslots/dirty bitmaps, host PTE walkers, POWER9 old/new HPTE format converters, TLB invalidation helpers, and per-vcpu MMIO HPTE cache.
- Integration role: implements the HPT-based guest ABI for non-radix guests directly in real mode, with later guest-exit code relying on saved `pgfault_*` fields and MMIO cache hints.
- Risks: heavy concurrency and hardware interaction. HPTE locking, rmap locking, delayed R/C-bit stabilization after invalidation, and `mmu_invalidate_seq` retry logic are easy to break. Real-mode paths also translate vmalloc addresses manually.
- Study notes: start with `kvmppc_do_h_enter()` and `kvmppc_do_h_remove()` to understand the lifecycle of an HPTE, then map how `kvmppc_hpte_hv_fault()` reuses revmap/MMIO metadata on faults.

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_rm_xics.c`
- Purpose: real-mode XICS interrupt controller emulation, including ICP/ICS delivery state machines, resend/reject handling, passthrough interrupt completion, and host-core IPI redirection for waking unloaded VCPUs.
- Important symbols/configuration: tunables `h_ipi_redirect` and `kvm_irq_bypass`; `icp_rm_deliver_irq()` is the central delivery/retry engine; `xics_rm_h_xirr/h_ipi/h_cppr/h_eoi` implement major hypercalls in real mode; `kvmppc_deliver_irq_passthru()` handles direct MSI passthrough delivery and EOI.
- Dependencies: XICS structures (`kvmppc_xics`, `icp`, `ics_irq_state`), `local_paca`, host real-mode ops (`kvmppc_host_rm_ops_hv`), OPAL/XIVE interrupt plumbing, and KVM pending-exception bits.
- Integration role: keeps interrupt delivery in real mode when possible, only escalating to host mode when debug/EOI notifier/rm_action paths require it. It also mediates waking VCPUs not currently resident on a physical core.
- Risks: the ICP state machine relies on atomic 64-bit state transitions plus careful resend-map ordering. Lost wakeups, duplicate rejects, or stale `rm_action` state would directly break interrupt delivery. Passthrough paths also adjust host IRQ affinity dynamically.
- Study notes: understand the split between ICP state transitions (`cppr`, `mfrr`, `xisr`, `pending_pri`) and ICS per-source state (`priority`, `pq_state`, `resend`). The comments are unusually detailed and worth following closely.
