# Research: sources/bpf-next/arch/loongarch/kvm/exit.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/exit.c`
- Main guest-exit emulation logic: CPUCFG/CSR/IOCSR emulation, idle/hypercall handling, MMIO emulation, exception dispatch, and lazy auxiliary unit loading requests.
- Key decode paths are `kvm_trap_handle_gspr()` for privileged instruction exits, `kvm_emu_mmio_read/write()` for data faults that become MMIO, and `kvm_handle_fault()` which indexes `kvm_fault_tables[]` by exception code.
- IOCSR emulation bridges to `KVM_IOCSR_BUS`; MMIO emulation bridges to `KVM_MMIO_BUS`; both can complete in-kernel or return `KVM_EXIT_LOONGARCH_IOCSR` / `KVM_EXIT_MMIO` to userspace.
- Hypercall support distinguishes in-kernel service calls, user service exits (`KVM_EXIT_HYPERCALL`), PV IPI, PV steal-time notify, and SW debug exits.
- Risks/study notes: PC update/rollback is delicate; some handlers decrement `pc` or rely on `update_pc()` ordering; unsupported cases often inject `EXCCODE_INE`; CSR support depends on `get_gcsr_flag()` classification from `main.c`.
