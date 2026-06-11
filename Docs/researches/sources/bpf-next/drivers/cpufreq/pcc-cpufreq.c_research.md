# Research: sources/bpf-next/drivers/cpufreq/pcc-cpufreq.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/pcc-cpufreq.c`
- Purpose: ACPI PCC (Processor Clocking Control) firmware cpufreq driver using a shared-memory command channel plus a doorbell register.
- Important symbols: `struct pcc_header`, per-CPU `struct pcc_cpu` offsets, `pcc_cmd()`, `pcc_get_freq()`, `pcc_cpufreq_target()`, and ACPI evaluators `pcc_cpufreq_evaluate()` / `pcc_get_offset()`.
- Key logic: ACPI `PCCH` provides shared-memory and doorbell resources, `PCCP` provides per-CPU input/output offsets. Commands write request buffers, ring the doorbell, poll for `CMD_COMPLETE`, then read status/output fields.
- Dependencies/configuration: ACPI namespace methods `PCCH`, `PCCP`, optional `_OSC`; shared memory mapped with `ioremap`; global spinlock serializes firmware channel access.
- Integration role: firmware-mediated cpufreq driver when BIOS exposes PCC instead of native scaling interfaces; disables auto dynamic switching on systems with more than 4 CPUs.
- Risks: single global command channel is a bottleneck; polling-based completion and fixed loop count may fail on slow firmware; frequency calculations are percent-of-nominal and depend on firmware correctness.
- Study notes: focus on the ACPI contract first. The driver logic is simple once the shared-memory format and per-CPU offsets are understood.
