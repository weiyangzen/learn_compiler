# Research: sources/bpf-next/drivers/acpi/acpica/exsystem.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exsystem.c`
- Purpose: wraps OS synchronization/sleep services so AML execution can block safely without holding interpreter locks.
- Important symbols/config: wait helpers first attempt non-blocking acquire then call `acpi_ex_exit_interpreter` before blocking and `acpi_ex_enter_interpreter` after wake; `acpi_ex_system_do_stall` enforces ACPICA’s relaxed 255 µs upper bound with warnings above 100 µs.
- Dependencies/integration: used by opcode handlers for `Sleep`, `Stall`, `Wait`, `Signal`, `Reset`, mutex acquisition, and event handling; depends on OS semaphore/mutex APIs.
- Risks/study notes: `ResetEvent` replaces the semaphore object entirely, which assumes no external holder needs old state. Sleep duration is clamped to `ACPI_MAX_SLEEP`, preventing extreme AML delays.
