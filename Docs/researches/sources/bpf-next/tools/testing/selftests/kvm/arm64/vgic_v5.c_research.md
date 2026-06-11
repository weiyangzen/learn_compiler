# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/vgic_v5.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/vgic_v5.c`
Purpose: minimal selftest for KVM’s VGICv5 device, focused on userspace-drivable PPIs and guest-side GICv5 instruction flow. Important symbols: guest sync commands (`GUEST_CMD_*`), `guest_irq_handler()`, `guest_code()`, `test_vgic_v5_ppis()`, and `KVM_DEV_ARM_VGIC_USERSPACE_PPIS` readback. Dependencies/integration: depends on `arm64/gic_v5.h`, VGICv5 device creation, guest IRQ exception handling, and direct `_kvm_irq_line()` injection of PPI 3. Risks/study notes: coverage is intentionally narrow; `max_phys_size` is computed but unused in visible tests; guest logic assumes SW_PPI is always userspace-drivable and uses syncs to orchestrate line assertion/deassertion.
