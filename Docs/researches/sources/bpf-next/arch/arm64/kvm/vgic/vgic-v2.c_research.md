# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-v2.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v2.c`

- Purpose: VGICv2 backend tied to GICH/GICV hardware: LR programming, VMCR/APR save/restore, deactivation semantics, CPU interface mapping, and probe/registration.
- Important symbols/config:
  - LR lifecycle: `vgic_v2_compute_lr()`, `vgic_v2_populate_lr()`, `vgic_v2_fold_lr()`, `vgic_v2_fold_lr_state()`.
  - `vgic_v2_deactivate()` handles trapped DIR/deactivation when EOImode is enabled.
  - VMCR translation is explicit in `vgic_v2_set_vmcr()` / `vgic_v2_get_vmcr()`.
  - Resource mapping/probe: `vgic_v2_map_resources()`, `vgic_v2_probe()`, with static key `vgic_v2_cpuif_trap`.
- Dependencies/integration:
  - Uses shared `struct vgic_irq` state and AP-list machinery from the common VGIC core.
  - Registers v2 device ops via `kvm_register_vgic_device(KVM_DEV_TYPE_ARM_VGIC_V2)`.
  - Interfaces directly with MMIO CPU interface/device mappings and host GIC control registers (`GICH_*`).
- Risks:
  - GICv2 SGI semantics are notably awkward; code comments explicitly admit lossy source restoration and migration limitations.
  - LR folding and EOICOUNT replay are correctness-critical for active/pending state.
  - Probe can fall back to trapping when GICV mapping is unsafe, affecting performance.
- Study notes:
  - Read with `vgic-mmio-v2.c`: this file is the run-time backend, while `vgic-mmio-v2.c` is the guest-visible register model.
  - Compare LR handling with `vgic-v3.c` to see what changes with ICH-based hardware.
