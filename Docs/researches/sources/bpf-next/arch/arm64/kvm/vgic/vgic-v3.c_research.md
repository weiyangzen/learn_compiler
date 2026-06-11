# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-v3.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v3.c`

- Purpose: VGICv3 backend for LR programming, VMCR translation, GICv3 probe/setup, redistributor/distributor resource validation, LPI pending-table save support, and runtime trap policy.
- Important symbols/config:
  - LR lifecycle mirrors v2 with 64-bit ICH LRs: `vgic_v3_compute_lr()`, `vgic_v3_populate_lr()`, `vgic_v3_fold_lr()`, `vgic_v3_fold_lr_state()`, `vgic_v3_deactivate()`.
  - `vgic_v3_configure_hcr()` decides ICH trap/maintenance bits based on pending/active-overflow and DIR-trap needs.
  - VMCR translation in `vgic_v3_set_vmcr()` / `vgic_v3_get_vmcr()` differs depending on whether KVM is emulating v2-on-v3 or native v3.
  - Probe/trap configuration uses early params: `group0_trap`, `group1_trap`, `common_trap`, `dir_trap`, `gicv4_enable`.
  - Resource helpers include `vgic_v3_rdist_overlap()`, `vgic_v3_check_base()`, `vgic_v3_rdist_free_slot()`, `vgic_v3_map_resources()`.
- Dependencies/integration:
  - Directly consumed by `vgic-mmio-v3.c` and device registration in `vgic-kvm-device.c`.
  - Cooperates with nested v3 (`vgic-v3-nested.c`) and GICv4 (`vgic-v4.c`).
  - Uses hypervisor calls for ICH state save/restore and probe info.
- Risks:
  - Trap policy is hardware-quirk dependent; `broken_seis` and capability checks alter runtime behavior.
  - LPI pending-table save path temporarily unmaps all vPEs for GICv4.1 to fetch authoritative VLPI state.
  - Deactivation handling is delicate because EOImode and cross-CPU active SPIs interact with LR overflow.
- Study notes:
  - This is the main v3 backend file; pair it with `vgic-mmio-v3.c` and `vgic-its.c`.
  - The early-param trap configuration is worth noting because it changes guest/sysreg performance characteristics.
