# Research: sources/bpf-next/arch/loongarch/kvm/Kconfig

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/Kconfig`
- Defines LoongArch KVM availability and dependencies.
- `config KVM` requires `AS_HAS_LVZ_EXTENSION && 64BIT` and selects generic KVM capabilities such as IRQ routing, IRQ chip, MSI, dirty-log helpers, MMIO, and optional guest perf events.
- Integration role is build gating: no LoongArch KVM code is enabled without hardware virtualization support and 64-bit mode.
- Study note: feature selection implies the implementation relies heavily on generic KVM core infrastructure rather than being fully standalone.
