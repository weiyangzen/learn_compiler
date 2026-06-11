# Research: sources/bpf-next/drivers/hid/usbhid/hid-pidff.h

Source group: `group-001872-3576bdbbf8a8`
Grouped report: `Docs/researches/groups/group-001872-3576bdbbf8a8_research.md`

## `sources/bpf-next/drivers/hid/usbhid/hid-pidff.h`
Purpose: public header for the USB HID PID force-feedback helper, mainly defining quirk bits and init entry points.

Important symbols/configuration: `HID_PIDFF_QUIRK_*` flags describe tolerated descriptor omissions (`MISSING_DELAY`, `MISSING_PBO`, `MISSING_NEG_*`, `MISSING_DEADBAND`) and behavior overrides (`PERMISSIVE_CONTROL`, `FIX_CONDITIONAL_DIRECTION`, `PERIODIC_SINE_ONLY`). `hid_pidff_init()` and `hid_pidff_init_with_quirks()` are exported only when `CONFIG_HID_PID` is enabled; otherwise they are `NULL` macros.

Dependencies/integration: Included by PID-capable USB HID drivers that want to enable force feedback. It depends only on `<linux/hid.h>` and the HID config symbol.

Risks: The `NULL` macro fallback requires callers to treat these as optional hooks correctly; misuse could become a compile/runtime hazard outside the intended pattern. Quirk bits encode compatibility policy, so adding new ones changes ABI-like behavior between low-level drivers and this helper.

Study notes: Use this file as the quirk vocabulary reference when reading `hid-pidff.c`; almost every optional path in that implementation is keyed off these defines.
