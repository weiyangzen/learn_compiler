# Research: sources/bpf-next/drivers/hid/i2c-hid/Kconfig

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/Kconfig`
- Purpose: Build-time configuration menu for HID-over-I2C transport support and its firmware-environment frontends.
- Important symbols/configuration: `I2C_HID` is the menu root; `I2C_HID_ACPI`, `I2C_HID_OF`, `I2C_HID_OF_ELAN`, and `I2C_HID_OF_GOODIX` are selectable frontends; `I2C_HID_CORE` is the hidden common transport symbol selected by frontends.
- Dependencies: Root depends on `I2C`; most entries also depend on `DRM || !DRM`, which is the kernel idiom preventing built-in code from depending on modular DRM helpers. OF-specific frontends depend on `OF`; ACPI frontend depends on `ACPI`.
- Integration role: Defines which modules are built (`i2c-hid-acpi`, `i2c-hid-of`, `i2c-hid-of-elan`, `i2c-hid-of-goodix`, plus shared `i2c-hid` core).
- Risks: The hidden `I2C_HID_CORE` symbol must remain selected by every frontend; forgetting that would break shared-object linkage. The DRM dependency is easy to misread but is intentional module/built-in compatibility plumbing.
- Study notes: This file documents intended platform split: ACPI systems, generic OF systems, and vendor-specific OF shims for Elan/Goodix.
