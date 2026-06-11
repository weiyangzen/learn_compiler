# Research: sources/bpf-next/arch/x86/include/asm/acpi.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/acpi.h`
- Purpose: main x86 ACPI architecture header exposing globals, hooks, and arch-specific helpers.
- Important symbols/config: ACPI state globals, GSI hooks, wakeup-address helpers, MADT/processor capability helpers, root-pointer helpers, APEI attribute/reporting helpers, and many `CONFIG_ACPI`/`CONFIG_XEN_PV` conditionals.
- Dependencies/integration: ties ACPI core to x86 init, Xen, NUMA, APEI, LAPIC/IOAPIC, and processor capability reporting.
- Risks/study notes: behavior varies substantially with build config and virtualization mode. Notable special cases: Xen PV wakeup-address skip, AMD C-state limitations, and APEI always using `PAGE_KERNEL_NOENC`.
