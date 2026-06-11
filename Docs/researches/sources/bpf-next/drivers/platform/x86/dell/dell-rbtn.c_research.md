# Research: sources/bpf-next/drivers/platform/x86/dell/dell-rbtn.c

Source group: `group-003082-64e21d017497`
Grouped report: `Docs/researches/groups/group-003082-64e21d017497_research.md`

## `sources/bpf-next/drivers/platform/x86/dell/dell-rbtn.c`
- Purpose: ACPI driver for Dell airplane-mode switch devices, exposing either an rfkill switch or an input hotkey depending on hardware type.
- Important symbols:
  - ACPI methods: `CRBT` identifies device type, `GRBT` reads switch state, `ARBT` enables/disables device reporting.
  - `enum rbtn_type` distinguishes toggle-button vs slider-switch hardware.
  - Exported notifier chain `dell_rbtn_notifier_register/unregister()` lets other modules consume slider events and optionally suppress this driver’s own rfkill devices.
- Dependencies/config: ACPI platform device, rfkill, input, PM sleep, notifier chains.
- Integration role:
  - `dell-laptop` can subscribe to its notifier to receive hardware slider events while using SMBIOS to control actual radios.
  - If no consumer subscribes, slider devices expose their own rfkill object; toggle devices emit `KEY_RFKILL`.
- Risks:
  - Global `auto_remove_rfkill` changes semantics when another module registers for notifications.
  - Resume path depends on asynchronously clearing a `suspended` flag to ignore spurious ACPI notifications.
- Study notes: this file is mostly event-routing glue; it does not itself toggle radios in firmware.
