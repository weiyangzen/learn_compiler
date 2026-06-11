# Research: sources/bpf-next/arch/x86/kernel/apic/probe_64.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/probe_64.c`
- Purpose: 64-bit APIC driver probing and ACPI MADT OEM-based backend override.
- Important symbols:
  `x86_64_probe_apic()` first calls `enable_IR_x2apic()`, then scans registered APIC drivers for `probe()`;
  `default_acpi_madt_oem_check()` scans drivers for a matching `acpi_madt_oem_check()` and installs the first match.
- Dependencies: APIC driver registration array, x2APIC/interrupt-remapping setup from `apic.c`.
- Integration role: 64-bit driver-selection entry point; lets OEM IDs or x2APIC state replace the default physical-flat backend.
- Risks/study notes: driver order again matters; `enable_IR_x2apic()` can change the eventual candidate set by enabling x2APIC before probing.
