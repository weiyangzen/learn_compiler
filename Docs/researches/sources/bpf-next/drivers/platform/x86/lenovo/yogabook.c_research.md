# Research: sources/bpf-next/drivers/platform/x86/lenovo/yogabook.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/yogabook.c`
- Purpose: Switches Yoga Book keyboard-half hardware between capacitive keyboard and Wacom digitizer modes, with both Android-style platform and Windows-style WMI entrypoints.
- Important symbols: `struct yogabook_data`, mode flags, shared workqueue logic `yogabook_work()`, per-transport probe/remove functions, PM callbacks, keyboard backlight helpers.
- Dependencies/integration: Talks to ACPI, GPIOs, PWM, LEDs, I2C child devices, platform driver, and WMI driver. It manages driver binding/unbinding of existing keyboard/digitizer devices via `device_release_driver()` and `device_reprobe()`.
- Behavior details: Mode changes are deferred to a workqueue because binding operations can call back into ACPI. Tablet-mode GPIO suppresses both keyboard and digitizer; explicit digitizer-mode toggles choose one of the two devices.
- Risks: This code assumes concrete child device names/ACPI IDs and active drivers. Runtime correctness depends on reprobe succeeding. Removal paths manually free IRQs and restore devices, so ordering matters.
- Study notes: The same core state machine is reused for two hardware variants; only discovery and backlight transport differ.
