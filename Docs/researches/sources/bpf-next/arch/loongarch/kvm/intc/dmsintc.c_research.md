# Research: sources/bpf-next/arch/loongarch/kvm/intc/dmsintc.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/intc/dmsintc.c`
- Implements a KVM device for LoongArch DMSINTC/MSI message interrupt routing.
- `dmsintc_inject_irq()` drains per-vCPU `vector_map[]` atomics into guest hardware CSR ISR registers (`ISR0..ISR3`); `dmsintc_deliver_msi_to_vcpu()` maps MSI vectors to `INT_AVEC`.
- `dmsintc_set_irq()` decodes target CPU and vector from the MSI message address using `AVEC_*` shifts/masks and forwards to the target vCPU.
- Device attributes in `kvm_dmsintc_ctrl_access()` configure message base/size once and derive `cpu_mask` from the base address bit layout.
- Risk: `vector[]` locals are not initialized before conditional assignment in `dmsintc_inject_irq()`, so any zero `old` path leaves an uninitialized element later tested; that is a concrete correctness issue visible here.
