# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/vgic.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/vgic.c`
- Purpose: host-side ARM vGICv3 and ITS setup/manipulation helpers for KVM selftests.
- Key symbols: `kvm_supports_vgic_v3()`, `__vgic_v3_setup()`, `__vgic_v3_init()`, `vgic_v3_setup()`, IRQ inject/state helpers (`kvm_arm_irq_line()`, `kvm_irq_write_ispendr()`, `kvm_irq_write_isactiver()`), and `vgic_its_setup()`.
- Dependencies/integration: uses KVM device ioctls/groups to create and configure `KVM_DEV_TYPE_ARM_VGIC_V3` and `KVM_DEV_TYPE_ARM_VGIC_ITS`, then maps guest-visible GIC/ITS MMIO regions via `virt_map()`.
- Risks/study notes: private IRQ register pokes currently assume vCPU0 for SGIs/PPIs. The setup ordering matters: vCPUs must already exist before `vgic_v3_setup()` because redistributor sizing depends on `nr_vcpus`.
