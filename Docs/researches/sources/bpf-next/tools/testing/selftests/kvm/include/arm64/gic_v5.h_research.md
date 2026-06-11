# Research: sources/bpf-next/tools/testing/selftests/kvm/include/arm64/gic_v5.h

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/gic_v5.h`
Purpose: GICv5 instruction and field definition header plus inline guest helpers to enable/disable CPU interrupt handling. Important symbols: `GICV5_OP_*` instruction encodings, field masks for CD* / GICR CD* operations, barrier instruction emitters `gsb_ack()` / `gsb_sys()`, default priority helpers, and `gicv5_cpu_enable_interrupts()`. Dependencies/integration: used by `vgic_v5.c`; depends on sysreg/barrier headers and `processor.h`. Risks/study notes: helper functions are defined directly in the header without `static inline`, so inclusion discipline matters; semantics are tightly coupled to new GICv5 system instructions rather than MMIO programming.
