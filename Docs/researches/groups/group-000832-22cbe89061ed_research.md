## `sources/bpf-next/arch/powerpc/kvm/bookehv_interrupts.S`
- Purpose: low-level Book E HV KVM entry/exit assembly for guest exceptions. It saves guest state into `struct kvm_vcpu`, switches back to host context, calls `kvmppc_handle_exit`, then either resumes guest or returns to `kvm_vcpu_run()`.
- Important symbols/config: `kvm_handler_common` is the shared exception-save path; `kvm_handler`/`kvm_lvl_handler` generate per-interrupt stubs; `NEED_EMU`, `NEED_DEAR`, `NEED_ESR` control extra state capture; `__kvmppc_vcpu_run` and `kvmppc_resume_host` are the main host/guest transition points. `CONFIG_64BIT`, `CONFIG_KVM_EXIT_TIMING`, and BookE HV exception SPR differences heavily shape codegen.
- Dependencies: relies on KVM/PowerPC offset macros such as `VCPU_GPR()`, `VCPU_SHARED_*`, PACA/thread offsets, MAS register SPR definitions, and the C helper `kvmppc_handle_exit`.
- Integration role: this is the ABI-critical handoff between hardware exception state and higher-level KVM exit handling. It also preserves host PID/MAS/SPRG state and reinstalls guest MAS/SPRG/MSR/PC before `rfi`.
- Risks: very sensitive to struct layout drift and SPR semantics; bugs here corrupt host or guest register state. The conditional save/restore of nonvolatile GPRs based on resume flags is performance-critical but easy to mismatch with C-side expectations.
- Study notes: trace the state flow around `VCPU_SHARED_MSR`, MAS save/restore, PID switching, and the `RESUME_FLAG_*` contract with `kvmppc_handle_exit`.

## `sources/bpf-next/arch/powerpc/kvm/e500.c`
- Purpose: PR-mode e500 KVM core glue for vCPU lifecycle, processor compatibility, sregs/one-reg access, shadow PID management, TLB setup, and module registration.
- Important symbols/config: per-vCPU `vcpu_id_table` and per-CPU `pcpu_id_table` implement guest PID to shadow SID mapping; `kvmppc_e500_get_sid()` allocates/recovers mappings; `kvm_ops_e500` wires the e500 backend into generic KVM. `CONFIG_KVM_E500V2` gates shadow-ID logic.
- Dependencies: uses `booke.h`, `e500.h`, generic BookE helpers, TLB helpers from `e500_mmu.c`, and module init via `kvmppc_booke_init()`/`kvm_init()`.
- Integration role: this is the non-HV e500 backend registration and policy layer sitting above TLB emulation and below generic `powerpc.c`.
- Risks: SID allocation assumes preemption stays disabled across lookup/use; exhaustion forces `_tlbil_all()` and local table reset, so correctness depends on tight CPU-local invariants. `kvmppc_set_one_reg_e500()` appears to call `kvmppc_get_one_reg_e500_tlb()` instead of the setter, which looks suspicious.
- Study notes: compare how `shadow_pid`/`shadow_pid1` are maintained versus how `get_tlbmiss_tid()` and host shadow mappings consume them.

## `sources/bpf-next/arch/powerpc/kvm/e500.h`
- Purpose: shared declarations, per-vCPU state, TLB constants, helper accessors, and HV/PR conditional helpers for the e500 KVM implementation.
- Important symbols/config: `struct kvmppc_vcpu_e500` holds guest TLB arrays, private shadow-mapping metadata, host TLB1 reverse maps, implementation SPR state, and optional PID/ID-table state. Helper accessors like `get_tlb_*`, `get_cur_*`, and `tlbe_is_host_safe()` encode much of the emulation policy.
- Dependencies: depends on BookE 206 TLB entry layout, `vcpu->arch.shared` MAS/MSR state, and build-time mode split via `CONFIG_KVM_BOOKE_HV` and `CONFIG_KVM_E500V2`.
- Integration role: this header defines the core data model used by `e500.c`, `e500_emulate.c`, `e500_mmu.c`, and `e500_mmu_host.c`.
- Risks: helper semantics are subtle. Example: PR mode forces guest shadow mappings to `TS=1` via `get_tlb_sts()`, while HV mode uses real TID/TS/LPID. Incorrect use of `tlbe_is_host_safe()` could cause unsafe host TLB insertion.
- Study notes: keep `gtlb_arch` versus `gtlb_priv` separate mentally: one is guest-visible architectural state, the other is KVM’s host-shadow bookkeeping.

## `sources/bpf-next/arch/powerpc/kvm/e500_emulate.c`
- Purpose: e500-specific instruction and SPR emulation on top of generic BookE emulation, especially TLB operations, message send/clear, cache-lock instruction behavior, timer config exposure, and implementation-specific SPRs.
- Important symbols/config: opcode constants like `XOP_TLBWE`, `XOP_TLBSX`, `XOP_EHPRIV`; `kvmppc_core_emulate_op_e500()` dispatches instruction emulation; `kvmppc_core_emulate_mtspr_e500()`/`mfspr` virtualize MAS, PID, L1CSR, HID, MMUCFG/EPTCFG-related state. `CONFIG_KVM_E500MC`, `CONFIG_KVM_BOOKE_HV`, `CONFIG_SPE_POSSIBLE`, and `CONFIG_ALTIVEC` change exposed behavior.
- Dependencies: delegates TLB instruction semantics to `e500_mmu.c` and falls back to `kvmppc_booke_emulate_*`.
- Integration role: this file is the e500 ISA personality layer used by both e500 PR and e500mc/HV-style backends.
- Risks: correctness depends on keeping shared MAS state and per-vCPU side storage coherent. `kvmppc_e500_emul_msgsnd()` uses `dbell2prio(rb)` instead of `param`, which stands out as a potential bug or at least a detail worth verifying.
- Study notes: map each emulated SPR to whether it lives in `vcpu->arch.shared`, `struct kvmppc_vcpu_e500`, or generic `vcpu->arch`.

## `sources/bpf-next/arch/powerpc/kvm/e500_mmu.c`
- Purpose: guest-visible e500 TLB emulation, lookup, invalidation, miss delivery, translation, userspace-configurable SW TLB geometry, and guest TLB buffer allocation/ownership.
- Important symbols/config: `kvmppc_e500_tlb_index()` searches guest TLBs; `kvmppc_e500_deliver_tlb_miss()` synthesizes MAS0/1/2/6 for miss handlers; `kvmppc_e500_emul_tlbwe/tlbre/tlbsx/tlbivax/tlbilx` implement BookE MMU ops; `kvm_vcpu_ioctl_config_tlb()` lets userspace provide a shared TLB backing array. `KVM_CAP_SW_TLB` support depends on this file.
- Dependencies: uses helpers from `e500.h`, shadow-map operations from `e500_mmu_host.c`, SRCU/memslot APIs, and KVM one-reg/sregs interfaces.
- Integration role: this is the architectural MMU model for e500 guests, separate from host shadow insertion.
- Risks: range tracking for TLB1 (`tlb1_min_eaddr`/`max_eaddr`) is an optimization; stale bounds could hide entries from lookup if maintenance is wrong. `kvm_vcpu_ioctl_config_tlb()` remaps user pages into kernel space, so cleanup and geometry validation are security-critical.
- Study notes: distinguish guest TLB invalidation (`gtlb_arch` updates) from host shadow invalidation (`inval_gtlbe_on_host()` / `kvmppc_core_flush_tlb()`).

## `sources/bpf-next/arch/powerpc/kvm/e500_mmu_host.c`
- Purpose: host-shadow-TLB management for e500 KVM: map guest TLBE state into host TLB0/TLB1 entries, invalidate shadow entries, interact with host page tables, and handle host-side MMU notifier fallout.
- Important symbols/config: `tlbe_priv` flags drive shadow state (`E500_TLB_VALID`, `E500_TLB_BITMAP`, `E500_TLB_TLB0`, `E500_TLB_WRITABLE`); `kvmppc_e500_shadow_map()` resolves guest GPA to host PFN and derives WIMG/size; `write_stlbe()` installs shadow entries with correct TID/LPID; `kvmppc_core_flush_tlb()` drops all shadow bookkeeping. `CONFIG_KVM_BOOKE_HV` changes TID/LPID handling and enables `kvmppc_load_last_inst()`.
- Dependencies: reads host TLB geometry from SPRs, uses KVM memslots/fault-in APIs, Linux PTE walk helpers, and e500 guest TLB metadata from `e500_mmu.c`.
- Integration role: bridges guest software-managed TLB state to actual host hardware TLB entries for performance.
- Risks: many CPU-local assumptions: preemption-disabled SID allocation, IRQ-disabled `tlbwe/tlbsx`, global `host_tlb_params`, and broad flush-on-unmap behavior. Shadow sizing/alignment logic is subtle and failure-prone on large-page mappings.
- Study notes: follow the three cases separately: guest TLB0 to host TLB0, guest TLB1 to host TLB1, and guest TLB1 degraded to host TLB0 when only 4K shadowing is possible.

## `sources/bpf-next/arch/powerpc/kvm/e500_mmu_host.h`
- Purpose: minimal host-shadow MMU interface for the rest of e500 KVM.
- Important symbols/config: exports `inval_gtlbe_on_host()`, `e500_mmu_host_init()`, and `e500_mmu_host_uninit()`.
- Dependencies: only meaningful with `struct kvmppc_vcpu_e500` from `e500.h`.
- Integration role: keeps host shadow implementation details separated from guest MMU emulation.
- Risks: thin header, but the API shape shows that invalidation and init/uninit are lifecycle-critical across files.
- Study notes: use this as the boundary when tracing guest-side versus host-shadow-side MMU code.

## `sources/bpf-next/arch/powerpc/kvm/e500mc.c`
- Purpose: e500mc/e5500/e6500 backend for BookE HV-style virtualization, including LPID usage, guest doorbell delivery, guest-special SPR load/put, vCPU lifecycle, and module registration.
- Important symbols/config: `kvmppc_set_pending_interrupt()` injects guest doorbells via `ppc_msgsnd`; `kvmppc_core_vcpu_load_e500mc()` programs LPID/EPCR/MSRP/EPLC/EPSC/GIVOR/GSPRG/GSRR guest state into hardware; `last_vcpu_of_lpid` tracks local TLB ownership. `CONFIG_ALTIVEC` affects processor compatibility checks for e6500.
- Dependencies: uses e500 generic TLB/emulation code plus HV-specific helpers like `get_lpid()`, LPID allocator APIs from `powerpc.c`, and BookE init.
- Integration role: this is the KVM backend for embedded HV-capable Freescale/NXP cores, distinct from PR-mode `e500.c`.
- Risks: LPID sharing across SMT threads is a correctness workaround for lack of conditional TLB writes; mistakes here can leak or alias TLB state across vCPUs. Load/put paths touch many guest SPRs directly, so save/restore completeness matters.
- Study notes: compare with `e500.c` to see how HV mode removes shadow SID complexity and relies on hardware LPID/TLB partitioning instead.

## `sources/bpf-next/arch/powerpc/kvm/emulate.c`
- Purpose: generic PowerPC KVM instruction emulation for traps, `mfspr`, `mtspr`, decrementer behavior, and fallback dispatch to subarchitecture-specific emulators.
- Important symbols/config: `kvmppc_emulate_dec()` arms the host hrtimer for DEC; `kvmppc_emulate_instruction()` fetches the last instruction, decodes op/xop, handles generic cases, then calls `vcpu->kvm->arch.kvm_ops->emulate_op`. `CONFIG_PPC_BOOK3S` and `CONFIG_BOOKE` alter exception injection behavior.
- Dependencies: relies on generic register helpers, instruction decode macros from `asm/disassemble.h`, and backend `kvmppc_ops`.
- Integration role: top-level synchronous instruction trap handler shared across PowerPC KVM modes.
- Risks: instruction length handling is still fixed to 4 bytes in the final PC advance comment, so prefixed-instruction support would require care. Unsupported emulation paths can fall through to repeated guest faults if exception injection is wrong.
- Study notes: distinguish generic `mfspr`/`mtspr` coverage here from backend-specific SPR coverage in files like `e500_emulate.c`.

## `sources/bpf-next/arch/powerpc/kvm/emulate_loadstore.c`
- Purpose: generic trapped load/store emulation, especially for MMIO and for FP/VMX/VSX register formats and update-form addressing.
- Important symbols/config: `kvmppc_emulate_loadstore()` uses `analyse_instr()` to classify load/store forms and delegates actual access to `kvmppc_handle_load*()` / `kvmppc_handle_store()` / vector-specialized helpers. `CONFIG_PPC_FPU`, `CONFIG_ALTIVEC`, and `CONFIG_VSX` gate substantial paths.
- Dependencies: depends on MMIO completion helpers in `powerpc.c`, instruction analysis support from `asm/sstep.h`, and backend `giveup_ext` hooks for lazy FP/vector state.
- Integration role: this is the common slow path when a guest memory access traps and must be replayed in software.
- Risks: vector/MMIO sequencing uses per-vCPU counters and offsets, so partial completion across exits is stateful. Incorrect capability checks can turn missing FP/VSX/VMX enablement into silent state corruption instead of correct unavailable exceptions.
- Study notes: study the per-instruction metadata flow: decode -> set `vcpu->arch.mmio_*` fields -> common MMIO machinery in `powerpc.c`.

## `sources/bpf-next/arch/powerpc/kvm/fpu.S`
- Purpose: kernel-side helper stubs that execute PowerPC floating-point operations on provided operands/FPSCR/CR buffers, likely for emulation of FP instructions without open-coding each operation in C.
- Important symbols/config: macro families `FPS_*` generate single-precision helpers, `FPD_*` generate double-precision helpers, and `kvm_cvt_fd`/`kvm_cvt_df` do format conversion. Helpers explicitly load/store FPSCR via `mffs` and `MTFSF_L`.
- Dependencies: pure assembly depends on ABI register conventions and PowerPC FP instruction set; linked consumers are not shown here.
- Integration role: provides reusable binary-tooling-like execution shims for FP emulation support.
- Risks: ABI is implicit in comments and symbol naming; callers must pass correctly typed buffers. These routines also modify CR/FPSCR state intentionally, so misuse would be hard to debug.
- Study notes: separate the “single result only” helpers from the double/CR-aware helpers; the latter preserve CR updates from compare/classify instructions.

## `sources/bpf-next/arch/powerpc/kvm/guest-state-buffer.c`
- Purpose: guest state buffer/message utility layer for serializing/deserializing hypervisor guest-state elements, indexing them by ID, and issuing `H_GUEST_{SET,GET}_STATE` hypercalls.
- Important symbols/config: `kvmppc_gsb_new/free/put`, `__kvmppc_gse_put`, `kvmppc_gse_parse`, `kvmppc_gsid_*` classification/type/size/mask helpers, bitmap/parser helpers, and `kvmppc_gsm_*` message wrapper APIs. Endianness is explicit through `cpu_to_be*`.
- Dependencies: relies on guest-state ID ranges/types/macros and `plpar_guest_set_state()` / `plpar_guest_get_state()`.
- Integration role: this is an internal serialization protocol layer between KVM and pseries-style guest state hypercalls.
- Risks: `kvmppc_gsb_put()` does not capacity-check; callers must use higher-level checked helpers. `kvmppc_gsm_refresh_info()` validates `fill_info` presence but then calls `refresh_info`, which looks inconsistent and worth verification.
- Study notes: the flatten/unflatten mapping is central; it converts sparse ID namespaces into compact parser/bitmap indices.

## `sources/bpf-next/arch/powerpc/kvm/mpic.c`
- Purpose: in-kernel emulation of Freescale/OpenPIC MPIC, including MMIO register model, interrupt routing, CPU destination state, timers/IPIs/MSI, and KVM device integration.
- Important symbols/config: `struct openpic` is the controller model; `irq_source`, `irq_dest`, and `irq_queue` represent source/destination arbitration; `openpic_update_irq()` and `openpic_iack()` implement priority delivery and servicing transitions; `kvm_mpic_ops` exposes the device. Supports `KVM_DEV_TYPE_FSL_MPIC_20` and `_42`.
- Dependencies: uses KVM MMIO bus/device APIs, IRQ routing, userspace device attrs, and vCPU interrupt hooks like `kvm_vcpu_ioctl_interrupt()` / `kvmppc_core_dequeue_external()`.
- Integration role: provides the in-kernel interrupt controller backend for BookE guests using MPIC rather than XICS/XIVE.
- Risks: complex state machine with pending/activity/mask/delivery mode/servicing queues. Edge-triggered non-INT outputs are explicitly odd. Concurrency correctness relies on `opp->lock` around almost all state mutations.
- Study notes: study address-space partitioning first (`openpic_*_mmio` regions), then source update logic, then IACK/EOI servicing flow.

## `sources/bpf-next/arch/powerpc/kvm/powerpc.c`
- Purpose: generic PowerPC KVM core runtime: VM/vCPU lifecycle, capability negotiation, guest entry preparation, MMIO completion, PV hypercalls, register ioctls, interrupt-controller hookup, LPID allocation, and dispatch into backend `kvmppc_ops`.
- Important symbols/config: global backend pointers `kvmppc_hv_ops`/`kvmppc_pr_ops`; `kvmppc_prepare_to_enter()` is the pre-guest scheduler/request gate; `kvmppc_ld/st()` translate guest virtual accesses and handle magic-page overrides; `kvm_arch_vcpu_ioctl_run()` completes deferred MMIO/OSI/hcall/EPR state then calls `kvmppc_vcpu_run()`. Capability handling spans many `CONFIG_*` blocks.
- Dependencies: nearly every KVM PPC backend plugs in here through `kvmppc_ops`; also depends on generic KVM core, MMIO bus, memslots, hrtimers, and optional XICS/XIVE/MPIC/HV/pseries facilities.
- Integration role: this is the shared orchestration layer above backend-specific CPU/MMU/interrupt implementations.
- Risks: extremely feature-dense and compile-time fragmented. MMIO continuation for VSX/VMX is stateful across exits. Magic-page special cases alter normal translation semantics. Capability reporting is mode-dependent and easy to desynchronize from backend support.
- Study notes: mentally split the file into four themes: backend selection, guest-run loop, MMIO/load-store helpers, and ioctl/capability plumbing.
