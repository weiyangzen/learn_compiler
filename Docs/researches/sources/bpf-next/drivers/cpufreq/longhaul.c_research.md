# Research: sources/bpf-next/drivers/cpufreq/longhaul.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/longhaul.c`
- Purpose: cpufreq driver for older VIA C3/Cyrix parts using Longhaul/Powersaver MSRs, including optional software-driven voltage scaling.
- Important symbols: CPU/version constants (`TYPE_LONGHAUL_V1/V2`, `TYPE_POWERSAVER`), `mults[]`/`eblcr[]` mapping tables, `longhaul_table`, `longhaul_flags`, and module params `enable`, `scale_voltage`, `disable_acpi_c3`, `revid_errata`.
- Key logic: `longhaul_cpu_init()` identifies CPU model/stepping and selects multiplier tables; `longhaul_get_ranges()` derives valid frequency states; `longhaul_setstate()` performs the dangerous transition sequence with IRQ masking, PIC masking, PCI/ACPI arbitration control, and Longhaul MSR writes.
- Dependencies/configuration: x86 MSRs from `longhaul.h`, ACPI processor/C3 support, PCI northbridge/southbridge quirks, raw port I/O, single-CPU-only operation.
- Integration role: legacy hardware-specific cpufreq backend registered only when explicitly enabled; exit path restores max multiplier before unregistering.
- Risks: code explicitly warns it may be dangerous; lots of board/stepping heuristics, guessed FSB values, retry fallbacks, and low-level bus-master/arbitration manipulation. SMP and APIC configurations are rejected.
- Study notes: start with `longhaul_init()` gating conditions, then trace `longhaul_cpu_init()` and `longhaul_setstate()`. Voltage scaling is layered on top through encoded VID bits in `driver_data`.
