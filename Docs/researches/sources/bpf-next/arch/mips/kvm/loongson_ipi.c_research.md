# Research: sources/bpf-next/arch/mips/kvm/loongson_ipi.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/loongson_ipi.c`
- Purpose: MMIO model for Loongson-3 virtual IPI hardware.
- Important symbols/config: register base/offset constants, internal helpers `loongson_vipi_read()/write()`, KVM device ops `kvm_ipi_read()/write()`, initializer `kvm_init_loongson_ipi()`.
- Dependencies/integration: stores per-core state in `struct loongson_kvm_ipi` / `struct ipi_state`, registers four MMIO devices on `KVM_MMIO_BUS`, and injects/deasserts IRQ 6 via `kvm_vcpu_ioctl_interrupt()`.
- Risks/study notes: address decoding uses node bits from `addr >> 44` and core bits from `addr >> 8`; this is highly hardware-specific. Writes directly mutate status/buffer state under a spinlock, so side effects should stay symmetric with the guest device model.
