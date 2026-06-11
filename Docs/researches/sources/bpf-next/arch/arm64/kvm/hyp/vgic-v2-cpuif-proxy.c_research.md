# Research: sources/bpf-next/arch/arm64/kvm/hyp/vgic-v2-cpuif-proxy.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vgic-v2-cpuif-proxy.c`
- Purpose: emulates trapped guest accesses to the GICv2 virtual CPU interface MMIO window (`GICV`) from EL2.
- Important symbols: `__vgic_v2_perform_cpuif_access()` is the only public entry; `__is_be()` checks guest endianness from `SPSR`/`SCTLR`.
- Behavior: reconstructs the full fault IPA from `fault_ipa` plus `HFAR` offset, validates that the access lands inside `vgic->vgic_cpu_base..+KVM_VGIC_V2_CPU_SIZE`, rejects non-32-bit or unaligned accesses, bypasses deactivation registers, and proxies reads/writes against `kvm_vgic_global_state.vcpu_hyp_va`.
- Dependencies: uses KVM trap decode helpers (`kvm_vcpu_dabt_*`), guest register accessors (`vcpu_get_reg()`/`vcpu_set_reg()`), and `readl_relaxed()`/`writel_relaxed()` on the mapped virtual CPU interface.
- Integration role: fast-path in-hyp emulation for VGICv2 CPU interface MMIO, avoiding exit to the host for common accesses while still forcing normal exit for deactivation handling.
- Risks: correctness hinges on matching guest endianness and rejecting unsupported access sizes; anything above `GIC_CPU_DEACTIVATE` intentionally falls back to the slower path.
- Study notes: this is a narrow proxy, not a full VGIC model. The interesting part is the endian compensation around guest register values versus MMIO helpers.
