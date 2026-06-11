# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio-v3.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio-v3.c`

- Purpose: guest MMIO model for VGICv3 distributor and redistributors, including LPI property/pending-base registers, redistributor control, SGI dispatch, redistributor region registration, and some ITS capability exposure.
- Important symbols/config:
  - Generic byte helpers `extract_bytes()` and `update_64bit_reg()` are used across VGIC/ITS register emulation.
  - Capability helpers: `vgic_has_its()`, `vgic_supports_direct_msis()`, `system_supports_direct_sgis()`, `vgic_supports_direct_sgis()`.
  - Distributor misc handlers expose GICD_CTLR/TYPER/TYPER2/IIDR, including `nASSGIreq`/`nASSGIcap` support.
  - Redistributor LPI control centers on `vgic_lpis_enabled()`, `vgic_mmio_write_v3r_ctlr()`, `vgic_mmio_write_propbase()`, `vgic_mmio_write_pendbase()`, `vgic_mmio_write_invlpi()`, `vgic_mmio_write_invall()`.
  - Redistributor region registration flow is `vgic_v3_alloc_redist_region()` -> `vgic_register_all_redist_iodevs()` -> `vgic_register_redist_iodev()`.
- Dependencies/integration:
  - Calls into ITS/LPI code (`vgic_enable_lpis`, `vgic_its_inv_lpi`, `vgic_its_invall`) and common MMIO helpers.
  - Supplies register tables consumed by `vgic-mmio.c` and userspace register access in `vgic-kvm-device.c`.
- Risks:
  - PROPBASER/PENDBASER updates are lockless `cmpxchg64` loops and intentionally undefined once LPIs are enabled.
  - Direct SGI support mutates behavior of GICD_CTLR/TYPER2 and later v4/v4.1 flows.
  - Redistributor region setup is sensitive to ordering, overlap, and “legacy single region vs indexed regions” rules.
- Study notes:
  - The most important mental model is that v3 splits state across distributor and per-vCPU redistributors, unlike v2.
  - LPI lifecycle spans this file plus `vgic-its.c`; read them together.
