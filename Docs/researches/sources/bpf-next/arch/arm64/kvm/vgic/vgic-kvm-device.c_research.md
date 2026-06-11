# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-kvm-device.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-kvm-device.c`

- Purpose: KVM device-API front-end for VGIC v2/v3/v5 and ITS exposure to userspace. It validates attributes, routes register accesses, sets guest-visible MMIO base addresses, and registers per-version `kvm_device_ops`.
- Important symbols/config:
  - `vgic_check_iorange()` centralizes alignment/overflow/IPA-range validation for all VGIC/ITS base addresses.
  - `kvm_vgic_addr()` handles shared address attributes, including v3 redistributor region encoding (`KVM_VGIC_V3_ADDR_TYPE_REDIST_REGION`).
  - `vgic_set_common_attr()` / `vgic_get_common_attr()` implement generic groups such as `ADDR`, `NR_IRQS`, and `CTRL`.
  - Version-specific attr accessors: `vgic_v2_attr_regs_access()` and `vgic_v3_attr_regs_access()`.
  - `kvm_register_vgic_device()` chains registration of v2, v3+ITS, or v5 device ops.
- Dependencies/integration:
  - Depends on per-version MMIO helpers from `vgic-mmio-v2.c` / `vgic-mmio-v3.c`, and setup helpers like `vgic_init()`, `vgic_v3_set_redist_base()`, `vgic_v3_save_pending_tables()`, `kvm_vgic_register_its_device()`.
  - Acts as the userspace ABI boundary for migration/state manipulation.
- Risks:
  - Locking order matters: `slots_lock`, `kvm->lock`, `config_lock`, and all-vCPU stopping are used differently per attribute path.
  - Pre-init exceptions are explicit and narrow (`reg_allowed_pre_init()`); user tooling must respect initialization ordering.
  - v5 support is intentionally restrictive; many attribute groups return `-ENXIO`.
- Study notes:
  - Best read as the control-plane layer above the MMIO emulation files.
  - Useful anchor points are `kvm_vgic_addr()`, `vgic_v3_attr_regs_access()`, and the `*_has_attr()` functions, which define the exposed ABI surface.
