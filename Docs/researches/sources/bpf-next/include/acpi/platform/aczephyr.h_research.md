# Research: sources/bpf-next/include/acpi/platform/aczephyr.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/platform/aczephyr.h`
- Purpose: Zephyr OS ACPICA environment definition.
- Important symbols: fixed `ACPI_MACHINE_WIDTH 64`, aggressive disabling of ACPICA error/debug facilities, native RSDP pointer enablement, Zephyr includes, and `acpi_enable_dbg_print(bool)`.
- Dependencies/integration: selected when `__ZEPHYR__` is defined; provides a much lighter environment than Linux.
- Risks/study notes: this sets single-threaded and no-error-message defaults, so ACPICA behavior under Zephyr is intentionally stripped down. It is a good contrast case for how far `actypes.h`/`acenv.h` are parameterized.
