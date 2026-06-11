# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio-v2.c

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio-v2.c`

- Purpose: guest MMIO model for VGICv2 distributor and CPU interface, plus corresponding userspace register-access paths.
- Important symbols/config:
  - `vgic_mmio_read_v2_misc()` / `vgic_mmio_write_v2_misc()` implement `GIC_DIST_CTRL`, `CTR`, `IIDR`.
  - `vgic_mmio_uaccess_write_v2_misc()` uses IIDR revision writes to opt userspace into writable interrupt groups (`v2_groups_user_writable`), preserving migration compatibility.
  - SGI handling is explicit: `vgic_mmio_write_sgir()`, `vgic_mmio_read_sgipend()`, `vgic_mmio_write_sgipend{s,c}()`.
  - CPU interface state is mapped through `vgic_get_vmcr()` / `vgic_set_vmcr()` in `vgic_mmio_{read,write}_vcpuif()`.
  - Register layout is table-driven via `vgic_v2_dist_registers[]` and `vgic_v2_cpu_registers[]`.
- Dependencies/integration:
  - Relies on common MMIO helpers from `vgic-mmio.c` for enable/pending/active/priority/config behavior.
  - Hooks into KVM MMIO bus via `vgic_v2_init_dist_iodev()` and `vgic_v2_init_cpuif_iodev()`.
- Risks:
  - SGI semantics are architecture-specific and lossy in some migration/uaccess cases; source tracking is only approximate.
  - CPU target writes (`ITARGETSR`) pick first set bit as `target_vcpu`; behavior assumes classic GICv2 targeting rules.
  - IIDR-based behavior gating is compatibility-sensitive.
- Study notes:
  - This file is mostly a thin v2-specific veneer over the generic MMIO core.
  - Compare the register tables with `vgic-mmio-v3.c` to see which behaviors are shared versus architecture-specific.
