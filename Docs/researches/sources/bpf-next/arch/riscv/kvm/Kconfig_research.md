# Research: sources/bpf-next/arch/riscv/kvm/Kconfig

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kvm/Kconfig`
Kconfig entry for RISC-V KVM support. `CONFIG_KVM` depends on `RISCV_SBI && MMU`, selects generic KVM/IRQ/MSI/dirty-log infrastructure, and describes host-side virtualization support.

Integration role is feature gating for the KVM subtree. No code logic here, but the selects show expected generic subsystem dependencies.
