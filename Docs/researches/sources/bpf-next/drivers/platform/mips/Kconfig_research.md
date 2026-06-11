# Research: sources/bpf-next/drivers/platform/mips/Kconfig

Source group: `group-003074-56b1fa31b4a9`
Grouped report: `Docs/researches/groups/group-003074-56b1fa31b4a9_research.md`

## `sources/bpf-next/drivers/platform/mips/Kconfig`
- Purpose: Kconfig menu for MIPS platform-specific drivers.
- Important symbols/configuration:
  - Top-level menu: `MIPS_PLATFORM_DEVICES`, default `y`, depends on `MIPS`.
  - Child options:
    - `CPU_HWMON` for Loongson-3 CPU temperature monitoring, selects `HWMON`
    - `RS780E_ACPI` for Loongson RS780E PCH ACPI controller
    - `LS2K_RESET` for Loongson-2K1000 reset controller
- Dependencies/configuration:
  - Most options depend on `MACH_LOONGSON64`; some allow `COMPILE_TEST`.
- Integration role:
  - Controls whether objects in `drivers/platform/mips/Makefile` are built.
- Risks:
  - None in code flow; only build-time feature gating.
- Study notes:
  - This subtree is minimal and strictly Loongson-focused in the visible prompt.
