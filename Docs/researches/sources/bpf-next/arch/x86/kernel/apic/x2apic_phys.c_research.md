# Research: sources/bpf-next/arch/x86/kernel/apic/x2apic_phys.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/x2apic_phys.c`
- Purpose: physical-destination x2APIC driver and policy for maximum APIC ID / physical-mode selection.
- Important symbols:
  global `x2apic_phys`, `x2apic_max_apicid`;
  early param `x2apic_phys`;
  `x2apic_set_max_apicid()` propagates addressability limits into the active driver;
  `x2apic_fadt_phys()` reads ACPI FADT requirement;
  `apic_x2apic_phys` provides MSR-based APIC access and physical IPI routing.
- Dependencies: ACPI FADT, per-CPU APIC IDs, x2APIC MSR helpers, common APIC callbacks.
- Integration role: main x2APIC backend when physical mode is required or selected; also receives max-APIC-ID constraints from interrupt-remapping setup.
- Risks/study notes: driver selection depends on both BIOS/x2APIC state and FADT/command-line policy; physical mode is necessary when logical cluster mode is not desired or not supported.
