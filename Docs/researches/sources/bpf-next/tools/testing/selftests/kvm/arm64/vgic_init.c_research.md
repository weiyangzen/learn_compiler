# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/vgic_init.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/vgic_init.c`
Purpose: broad vgic initialization/UAPI regression suite for GICv2 and GICv3. Important symbols: `vm_gic`, region descriptors (`gic_v*_dist_region`, `*_redist_region`), address/overlap subtests, redistributor-region API tests, GICR_TYPER access checks, ITS region checks, sysreg accessibility checks, and `test_v3_nassgicap()`. Dependencies/integration: uses KVM device creation and attr groups for VGIC/VGIC-ITS, helper headers `vgic.h`, `gic_v3.h`, `processor.h`, and guest execution to trigger deferred validation on first `KVM_RUN`. Risks/study notes: several failures are only detectable at vCPU run time, not at attr-set time; GICv3 legacy `REDIST` and new `REDIST_REGION` APIs are intentionally incompatible; sysreg availability is subtly tied to priority-bit fields and not just `HAS_DEVICE_ATTR`.
