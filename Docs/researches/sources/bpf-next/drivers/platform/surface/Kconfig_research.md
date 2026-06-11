# Research: sources/bpf-next/drivers/platform/surface/Kconfig

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/surface/Kconfig`
- Purpose: top-level Kconfig menu for Microsoft Surface platform-specific drivers.
- Important configuration: `SURFACE_PLATFORMS` gate plus per-driver tristates such as `SURFACE_ACPI_NOTIFY`, `SURFACE_AGGREGATOR_*`, `SURFACE_DTX`, `SURFACE_HOTPLUG`, and `SURFACE_PLATFORM_PROFILE`.
- Dependencies: options express platform/build prerequisites (`ACPI`, `DMI`, `SPI`, `INPUT`, `SURFACE_AGGREGATOR`, `SURFACE_AGGREGATOR_BUS`, etc.), which shape which source files can be built.
- Integration role: exposes user-visible kernel config surface and includes the subordinate `drivers/platform/surface/aggregator/Kconfig`.
- Risks/study notes: several features depend on the aggregator core being enabled; the help text clarifies that registry/hub options instantiate devices but do not replace the actual function drivers.
