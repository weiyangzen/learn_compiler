# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio.c`

- Purpose: common MMIO/register-state engine shared by VGIC versions. It implements per-IRQ register semantics, userspace register access plumbing, MMIO dispatch, register lookup, and VMCR abstraction across v2/v3/v5.
- Important symbols/config:
  - Core register operations: group, enable, pending, active, priority, config, and line-level info.
  - `__read_pending()`, `__set_pending()`, `__clear_pending()` encapsulate tricky differences between guest access, userspace access, level IRQs, HW-backed IRQs, and v2 SGIs.
  - Active-state access is guarded by `vgic_access_active_prepare()/finish()` to avoid races with in-flight LR state.
  - `vgic_find_mmio_region()`, `vgic_get_mmio_region()`, `vgic_uaccess()`, `dispatch_mmio_{read,write}()` form the table-driven MMIO/uaccess framework.
  - `vgic_set_vmcr()` / `vgic_get_vmcr()` abstract version-specific CPU-interface control register layouts.
- Dependencies/integration:
  - Depends on `struct vgic_register_region` from `vgic-mmio.h`, device-specific region arrays from v2/v3 files, and lower VGIC IRQ helpers from `vgic.h`.
  - Central dispatch layer for KVM’s `kvm_io_gic_ops`.
- Risks:
  - This is where most shared behavioral subtleties live: pending vs line level, active-state migration correctness, mapped physical IRQ resampling, endianness conversions.
  - Functions often distinguish guest MMIO from userspace save/restore; mixing those semantics would break migration ABI.
- Study notes:
  - This file is the best entry point for understanding `struct vgic_irq` state transitions.
  - Follow one register class at a time: enable, pending, active, priority, config.
