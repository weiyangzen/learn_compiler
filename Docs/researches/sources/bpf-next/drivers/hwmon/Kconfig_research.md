# Research: sources/bpf-next/drivers/hwmon/Kconfig

Source group: `group-001877-c7db5adc84e4`
Grouped report: `Docs/researches/groups/group-001877-c7db5adc84e4_research.md`

## `sources/bpf-next/drivers/hwmon/Kconfig`
- Purpose: top-level Kconfig menu for hardware monitoring support, defining the `HWMON` subsystem gate and a very large catalog of sensor/fan/power driver options plus a few shared/internal symbols.
- Important symbols/config:
  - `menuconfig HWMON` is the global switch, `tristate`, `default y`, and depends on `HAS_IOMEM`.
  - Shared/internal knobs include `HWMON_VID` and `HWMON_DEBUG_CHIP`.
  - Driver entries are mostly `tristate` with explicit bus/platform dependencies (`I2C`, `SPI`, `PCI`, `USB_HID`, `ACPI_WMI`, `MFD_*`, `ARCH_*`, etc.), plus `select`/`imply` relationships into subsystems like `REGMAP_*`, `CRC8`, `THERMAL`, `WATCHDOG_CORE`.
  - Includes nested subtrees via `source "drivers/hwmon/occ/Kconfig"`, `peci/Kconfig`, and `pmbus/Kconfig`.
  - Some options define shared components rather than end-user drivers, e.g. `SENSORS_ADT7X10`, `SENSORS_LTC2947`, `SENSORS_NCT6775_CORE`, `SENSORS_SCH56XX_COMMON`.
- Dependencies:
  - Encodes build-time coupling across large parts of the kernel: I/O buses, platform firmware, MFD parents, thermal, watchdog, regmap, DMI, and architecture guards.
  - Works in tandem with `drivers/hwmon/Makefile`, which maps these symbols to object files and subdirectories.
- Integration role:
  - Governs visibility and buildability of all hwmon drivers in this directory.
  - Establishes module naming conventions in help text that should match object names in the Makefile.
  - Shared symbols (`*_CORE`, `HWMON_VID`) allow common code or helpers to build only when selected by concrete drivers.
- Risks:
  - Kconfig/Makefile drift is a maintenance risk because there are many symbols and many shared/helper objects.
  - `select` usage can pull in helper subsystems implicitly; wrong dependency modeling here can make configs compile but fail semantically elsewhere.
  - Some defaults and auto-detect toggles (`SENSORS_CROS_EC`, `SENSORS_SPD5118_DETECT`) have boot-time or probing implications.
- Study notes:
  - Best read as taxonomy plus dependency map, not as implementation.
  - For any given driver, check three things here: top-level dependency, selected helper libs, and whether it is a standalone driver or part of a shared core split.
