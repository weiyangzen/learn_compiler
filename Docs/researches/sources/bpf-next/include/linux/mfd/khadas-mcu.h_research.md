# Research: sources/bpf-next/include/linux/mfd/khadas-mcu.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/khadas-mcu.h`
Purpose: register map for the Khadas board-management MCU. Important symbols: read-only vendor password/MAC/USID/version/device-number registers, numerous writable boot-source enable and LED/IR/password/user-data registers, command/status registers for power-off, password checks, WOL init, and fan control, board-ID enum values, and `struct khadas_mcu` with device and regmap. Dependencies/integration: used by MFD children implementing power, WOL, fan, or board-info features over the MCU regmap. Risks/study notes: the interface exposes security-sensitive password registers and password-check command registers, so misuse could leak or overwrite credentials. Register comments encode access mode, which callers must honor since the header itself does not enforce RO/WO behavior.
