# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_rmhandlers.S

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_rmhandlers.S`
- Purpose: core real-mode Book3S HV KVM entry/exit path. It switches host threads into guest partition context, handles interrupts/exits before relocation is restored, and returns either to guest or to host highmem handlers.
- Important symbols/config: `kvmppc_hv_entry_trampoline`, `kvmppc_hv_entry`, `kvmppc_interrupt_hv`, `kvmppc_check_wake_reason`, `hcall_real_table`, `kvmppc_h_set_dabr/_xdabr`, PMU helpers, FP helpers, TM helpers. Heavy feature gating via `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_KVM_BOOK3S_HV_P8_TIMING`, `CONFIG_KVM_XICS`, `CPU_FTR_ARCH_207S`, `CPU_FTR_ARCH_300`, `CPU_FTR_TM`.
- Dependencies/integration: relies on PACA/HSTATE/VCPU/VCORE offsets from asm headers and calls many C helpers (`kvmhv_commence_exit`, `kvmppc_hpte_hv_fault`, `kvmppc_read_intr`, `kvmppc_realmode_machine_check`, `kvmppc_realmode_hmi_handler`, XICS real-mode handlers). It is the lowest-level glue between per-vcpu state in memory and architectural SPR state.
- Risks: extremely ordering-sensitive; many `sync/isync/lwsync`, LPID/SDR1/TB/LPCR transitions, and shared-thread coordination (`VCORE_ENTRY_EXIT`, `VCORE_IN_GUEST`, `VCORE_NAPPING_THREADS`). Bugs here are likely silent corruption or hard hangs rather than clean failures.
- Study notes: follow three flows separately: host->guest entry, interrupt/exit path via `kvmppc_interrupt_hv`, and nap/cede wakeup logic. The real-mode hypercall fast path is table-driven and only handles a narrow whitelist.
