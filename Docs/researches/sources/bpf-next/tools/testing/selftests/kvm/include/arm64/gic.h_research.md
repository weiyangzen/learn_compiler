# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/gic.h

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/gic.h`
Purpose: common abstract interface for guest-side GIC helpers and shared GIC layout constants. Important symbols: base GPA/GVA layout for ITS/DIST/RDIST, interrupt ID class boundaries, `IAR_SPURIOUS`, and function declarations for init, IRQ state manipulation, priority/group configuration, and LPI enablement. Dependencies/integration: uses `asm/kvm.h` types and is the common contract consumed by vgic tests and underlying GIC implementation code not shown here. Risks/study notes: the header currently exposes only `GIC_V3` in `enum gic_type`, so visible tests are aligned around GICv3 guest code paths even when host-side device coverage includes other VGIC versions.
