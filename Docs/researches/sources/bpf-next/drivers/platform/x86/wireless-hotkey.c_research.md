# Research: sources/bpf-next/drivers/platform/x86/wireless-hotkey.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/wireless-hotkey.c`
- Purpose/integration: tiny ACPI platform driver that exposes airplane-mode / wireless-button presses as `KEY_RFKILL` input events for several ACPI HIDs (`HPQ6001`, `WSTADEF`, `AMDI0051`, `LGEX0815`).
- Key symbols/deps/risks: `wireless_input_setup()` allocates and registers a plain input device; `wl_notify()` only accepts ACPI notify event `0x80` and emits a press/release pair; `module_platform_driver()` handles registration. Study note: everything here is event plumbing, with no state beyond the input device.
