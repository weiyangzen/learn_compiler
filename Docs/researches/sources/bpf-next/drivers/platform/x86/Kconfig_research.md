# Research: sources/bpf-next/drivers/platform/x86/Kconfig

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/x86/Kconfig`
- Purpose: umbrella Kconfig for x86 platform-specific drivers, including WMI consumers.
- Important config relevant here: `WMI_BMOF`, `ACER_WIRELESS`, `ACER_WMI`, and many other vendor drivers gated under `X86_PLATFORM_DEVICES`. `ACER_WMI` depends on `ACPI_WMI`, `ACPI_EC`, input/backlight/rfkill/hwmon pieces, and selects `ACPI_PLATFORM_PROFILE`.
- Integration role: this is where WMI core support becomes consumable by vendor drivers in `drivers/platform/x86`.
- Risks: dependency chains are deep; disabling `ACPI_WMI` removes a broad set of laptop feature drivers.
- Study notes: for this subset, the key relationship is `ACER_WMI -> ACPI_WMI`; the core bus lives under `drivers/platform/wmi`, while most vendor clients are selected here.
