# Research: sources/bpf-next/drivers/acpi/acpi_pad.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_pad.c`
- Purpose: ACPI Processor Aggregator driver. It idles a requested number of CPUs by spawning RT kernel threads that repeatedly execute `MWAIT`, with sysfs controls for idle percentage and round-robin period.
- Important symbols: `power_saving_mwait_init()`, `power_saving_thread()`, `round_robin_cpu()`, `set_power_saving_task_num()`, `_PUR` evaluation in `acpi_pad_pur()`, notification handling via `_OST`, and sysfs attrs `idlecpus`, `idlepct`, `rrtime`.
- Dependencies/integration: x86-only in practice, depends on MWAIT/CPUID/TSC behavior, ACPI `ACPI000C` notifications, platform driver registration, and CPU topology helpers.
- Risks/study notes: this is performance/power-policy code with real-time threads and low-level idle instructions, so small logic changes are system-wide. It also marks TSC unstable in some cases, which can affect unrelated timing subsystems.
