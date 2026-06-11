# Research: sources/bpf-next/arch/loongarch/include/asm/asm-extable.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/asm-extable.h`
Purpose: exception-table encoding helpers for LoongArch. Key items: exception types (`FIXUP`, `UACCESS_ERR_ZERO`, `BPF`), raw extable entry emitter macros for assembly and C, and packed data-field encoding for error/zero registers in uaccess fixups. Dependencies/integration: used by fault-tolerant assembly and exception-table search logic. Risks/study: register-number encoding relies on `gpr-num.h` helpers; fixup metadata is richer than the simple Hexagon tables.
