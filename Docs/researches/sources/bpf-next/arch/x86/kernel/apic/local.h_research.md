# Research: sources/bpf-next/arch/x86/kernel/apic/local.h

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/local.h`
- Purpose: internal APIC-local header for shared declarations and small helpers.
- Important symbols:
  x2APIC declarations (`x2apic_get_apic_id()`, `x2apic_send_IPI_*()`, `x2apic_max_apicid`);
  static key declaration `apic_use_ipi_shorthand`;
  `__prepare_ICR()` encodes vector and delivery mode, treating `NMI_VECTOR` specially;
  x2APIC helper `__x2apic_send_IPI_dest()`;
  declarations for default IPI and wait-idle helpers.
- Dependencies: jump labels, `asm/apic.h`, IRQ vector definitions.
- Integration role: common glue consumed by nearly every file in this directory.
- Risks/study notes: `__prepare_ICR()` only distinguishes fixed vs NMI delivery, so callers needing other delivery modes must not use it blindly.
