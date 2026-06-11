# Research: sources/bpf-next/arch/x86/include/asm/io_apic.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/io_apic.h`
Defines IO-APIC register/route-entry layouts plus the public API for IO-APIC discovery, mapping, save/restore, GSI-to-IRQ mapping, and setup/teardown. It integrates APIC, MP tables, IRQ domains, and PCI interrupt routing; risks are many config stubs and the packed route-entry union, which must match hardware precisely.
