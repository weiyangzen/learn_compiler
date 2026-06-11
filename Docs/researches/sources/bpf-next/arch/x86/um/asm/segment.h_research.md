# Research: sources/bpf-next/arch/x86/um/asm/segment.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/segment.h`
Purpose: exports TLS GDT slot bounds for UML. Important symbols: `GDT_ENTRY_TLS_ENTRIES`, `GDT_ENTRY_TLS_MIN/MAX`, `host_gdt_entry_tls_min`. Integration role: used by TLS management and thread setup. Risks/study notes: minimum slot is discovered from host in 32-bit UML, not a fixed compile-time constant.
