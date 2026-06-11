# Research: sources/bpf-next/drivers/pnp/pnpacpi/core.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/pnpacpi/core.c`
Purpose: ACPI protocol adapter that turns ACPI devices with valid PNP IDs into `pnp_dev` instances and maps `_CRS/_PRS/_SRS/_DIS` plus ACPI power methods onto PnP operations. Important symbols: `pnpacpi_protocol`, `pnpacpi_add_device()`, `pnpacpi_get_resources()/set_resources()/disable_resources()`, and optional wake/suspend helpers behind `CONFIG_ACPI_SLEEP`. Dependencies/integration: uses ACPI companions, enumerates via `acpi_get_devices()`, sets `pnp_platform_devices = 1`, and increments a private `num` index for device numbering. Risks/study notes: only devices with `_CRS` are surfaced; if `_SRS` is missing, the device can be visible and readable but not actually configurable.
