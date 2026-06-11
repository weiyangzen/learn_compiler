# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-v5.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-v5.c`

- Purpose: VGICv5 support, focused on system-register CPU interface and mostly hardware-managed PPIs rather than LR-based private interrupt queuing. Also registers optional v3-legacy compatibility mode on GICv5 hardware.
- Important symbols/config:
  - Probe/init path: `vgic_v5_probe()`, `vgic_v5_init()`, `vgic_v5_map_resources()`.
  - PPI capability discovery is centralized in `vgic_v5_get_implemented_ppis()` using `ppi_caps.impl_ppi_mask`.
  - PPI exposure/finalization: `vgic_v5_finalize_ppi_state()`, building `vgic_ppi_mask` and level/edge mask `vgic_ppi_hmr`.
  - Direct PPI handling uses custom IRQ ops: `vgic_v5_ppi_queue_irq_unlock()`, `vgic_v5_set_ppi_dvi()`, `vgic_v5_set_ppi_ops()`.
  - Save/restore and runtime sync center on `vgic_v5_{fold,flush}_ppi_state()`, `vgic_v5_{load,put,save_state,restore_state}()`, and a reduced `vgic_v5_{get,set}_vmcr()`.
- Dependencies/integration:
  - Reuses common VGIC structures but diverges strongly in private interrupt handling.
  - Can also register `KVM_DEV_TYPE_ARM_VGIC_V3` compatibility mode if `ARM64_HAS_GICV5_LEGACY` is present, enabling the shared v3 CPU-interface static branch.
- Risks:
  - Newer code path with substantial architectural differences; comments explicitly note unsupported nested GICv5 VMs.
  - Priority and enable semantics are simplified compared with v2/v3; only exposed/implemented PPIs are synchronized.
  - PPI handling avoids AP-list queuing, so assumptions from older VGIC code do not carry over.
- Study notes:
  - Treat this as a new backend rather than an incremental tweak to v3.
  - Key conceptual shift: PPIs are largely hardware-driven, and KVM mostly shadows/synchronizes state instead of fully emulating delivery.
