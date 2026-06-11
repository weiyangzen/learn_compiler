# Research: sources/bpf-next/include/acpi/nfit.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/nfit.h`
- Purpose: tiny front-door for ACPI NFIT helpers exposed to other kernel code.
- Important symbols: `nfit_get_smbios_id(u32 device_handle, u16 *flags)`.
- Dependencies/integration: gated by `CONFIG_ACPI_NFIT`; otherwise returns `-EOPNOTSUPP`. This likely bridges NFIT device handles to SMBIOS identity data.
- Risks/study notes: callers must treat support as optional and handle the config-off stub. The `device_handle` format itself is defined in `actbl2.h`.
