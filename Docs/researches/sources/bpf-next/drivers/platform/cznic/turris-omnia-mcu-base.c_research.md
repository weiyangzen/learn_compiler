# Research: sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-base.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-base.c`
- Purpose: core I2C driver for the Turris Omnia MCU; probes firmware capabilities, exports sysfs metadata, and registers optional subsystems.
- Important symbols: exported `omnia_cmd_write_read()` wraps a 1- or 2-message I2C transfer; `omnia_mcu_read_features()` reads status/features with fallback from 32-bit to 16-bit feature format; `omnia_mcu_read_board_info()` parses serial/MAC/revision; probe chains into sys-off, watchdog, gpio, keyctl, and TRNG registration.
- Dependencies/config: I2C, `linux/turris-omnia-mcu-interface.h`, feature-specific registration functions from the local header, sysfs attribute groups with visibility gating.
- Integration role: central owner of `struct omnia_mcu`; everything else hangs off its populated feature bitmap and cached board metadata.
- Risks: feature discovery has compatibility branches for old firmware, so downstream behavior is firmware-version-sensitive; bootloader-running state only warns; board-info visibility depends on feature bit presence.
- Study notes: the printed firmware hashes and feature-missing notices make this file both probe logic and diagnostics surface.
