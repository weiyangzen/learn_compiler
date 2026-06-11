# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/gic_v3.h

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/gic_v3.h`
Purpose: large register/bitfield definition header for GICv3, redistributors, ITS, and CPU interface registers used by guest and host-side selftests. Important symbols: distributor/redistributor/ITS register offsets, `GICD_TYPER*`, `GICR_TYPER*`, cacheability/shareability encoding macros, LPI/virtual LPI baser fields, ITS command opcodes, and ICC/ICH system register field masks. Dependencies/integration: foundational constant source for vgic, ITS, and IRQ tests. Risks/study notes: many helpers encode architectural packing assumptions; several macros model subtle GICv3/v4/v4.1 differences, so tests using them are sensitive to correct field interpretation.
