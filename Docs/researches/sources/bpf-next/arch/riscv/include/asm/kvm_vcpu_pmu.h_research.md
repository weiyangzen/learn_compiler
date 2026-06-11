# Research: sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_pmu.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_pmu.h`
Defines KVM virtual PMU structures and APIs when `CONFIG_RISCV_PMU_SBI` is enabled, including firmware/hardware counter bookkeeping, snapshot buffers, CSR read handlers, and SBI-facing PMU operations. This is both ABI- and state-heavy: counter indices, bitmap sizes, CSR exposure, and snapshot GPA fields directly shape guest PMU behavior.
