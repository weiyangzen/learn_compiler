# Research: sources/bpf-next/arch/x86/kernel/mpparse.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/mpparse.c`
- Purpose: scans, validates, parses, and optionally rewrites Intel MP tables for SMP/APIC/IOAPIC configuration.
- Key symbols/config: `mpparse_find_mptable()`, `mpparse_parse_early_smp_config()`, `mpparse_parse_smp_config()`, `smp_read_mpc()`, `construct_default_ISA_mptable()`, `update_mp_table()`, early params `update_mptable` and `alloc_mptable`.
- Dependencies/integration: uses BIOS/EBDA scanning, early memremap, memblock reservation, LAPIC/IOAPIC and bus registration helpers, ACPI presence checks, ELCR fallback logic, and late init rewriting via stored `mp_irqs`.
- Risks/study notes: parser can fall back to default tables or ELCR-derived IRQ polarity/trigger when firmware data is missing; rewrite path can patch in place or allocate a new MP table block and repoint the MP floating pointer; many paths are BIOS-bug recovery code rather than clean steady-state logic.
