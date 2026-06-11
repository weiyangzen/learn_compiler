# Research: sources/bpf-next/arch/loongarch/kvm/intc/eiointc.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/intc/eiointc.c`
- Emulates the LoongArch EIOINTC external interrupt controller as IOCSR-mapped KVM devices, with both normal and virtual-extension register spaces.
- Core state update helpers are `eiointc_set_sw_coreisr()`, `eiointc_update_irq()`, and `eiointc_update_sw_coremap()`, which translate IRQ status plus guest-programmed core/IP routing into per-vCPU pending host interrupts (`INT_HWI0 + ipnum`).
- `kvm_eiointc_read/write()` expose hardware register ranges like `NODETYPE`, `IPMAP`, `ENABLE`, `COREISR`, `COREMAP`; `kvm_eiointc_virt_read/write()` expose virtual extension feature/config registers.
- KVM device attrs support controller init/load-finished and raw register state migration via `KVM_DEV_LOONGARCH_EXTIOI_*` groups.
- Risks/study notes: encoding modes (`EIOINTC_ENABLE_INT_ENCODE`, `CPU_ENCODE`) change how `ipmap/coremap` bytes are interpreted; many updates happen under one spinlock and may reroute live interrupts.
