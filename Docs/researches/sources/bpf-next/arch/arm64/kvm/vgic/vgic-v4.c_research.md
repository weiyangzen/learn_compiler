# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-v4.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v4.c`

- Purpose: bridge layer for GICv4/v4.1 direct injection. It upgrades emulated LPIs/SGIs into hardware-backed VLPIs/vSGIs, manages vPE residency and doorbells, and syncs guest-visible IRQ state with ITS/GICv4 hardware.
- Important symbols/config:
  - Doorbell path: `vgic_v4_doorbell_handler()`, `DB_IRQ_FLAGS`, `vgic_v4_want_doorbell()`.
  - vSGI conversion for GICv4.1: `vgic_v4_enable_vsgis()`, `vgic_v4_disable_vsgis()`, `vgic_v4_configure_vsgis()`.
  - vPE lifecycle: `vgic_v4_init()`, `vgic_v4_teardown()`, `vgic_v4_load()`, `vgic_v4_put()`, `vgic_v4_commit()`.
  - VFIO/MSI forwarding path: `kvm_vgic_v4_set_forwarding()` and `kvm_vgic_v4_unset_forwarding()`.
- Dependencies/integration:
  - Deeply depends on ITS code (`vgic_msi_to_its`, `vgic_its_resolve_lpi`) and kernel ITS/GICv4 APIs (`its_map_vlpi`, `its_make_vpe_resident`, `its_alloc_vcpu_irqs`).
  - Extends normal VGIC IRQ state by setting `irq->hw`, `host_irq`, and vPE/vLPI associations.
- Risks:
  - Multiple fallback paths silently leave interrupts in software-emulated mode if mapping or translation fails; behavior is correct but performance-sensitive.
  - Residency, doorbell state, and nested-vCPU states interact; comments call out races around non-residency and GICv4.1.
  - `MOVI/MOVALL`-style retargeting complexity is pushed into other layers but reflected here through mapping updates.
- Study notes:
  - Best understood as an optimization layer on top of the v3 ITS/LPI model, not a separate interrupt model.
  - Follow `kvm_vgic_v4_set_forwarding()` to see how a guest LPI becomes a host-managed VLPI.
