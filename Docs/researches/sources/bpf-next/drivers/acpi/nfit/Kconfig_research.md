# Research: sources/bpf-next/drivers/acpi/nfit/Kconfig

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/nfit/Kconfig`
- Purpose: Kconfig surface for the ACPI NFIT/NVDIMM driver and an opt-in debug control for security command payloads.
- Important symbols/config: `CONFIG_ACPI_NFIT` depends on 64-bit physical addresses, block layer, and pmem API; selects `LIBNVDIMM`. `CONFIG_NFIT_SECURITY_DEBUG` depends on `ACPI_NFIT`.
- Dependencies: build-time only; runtime code is elsewhere under `drivers/acpi/nfit/`.
- Integration role: enables ACPI NFIT probing and libnvdimm tree registration, plus optional verbose security debugging.
- Risks: security debug option is explicitly sensitive because command payloads may contain clear-text secrets.
- Study notes: this file tells you NFIT is layered on top of libnvdimm rather than implementing a standalone storage stack.
