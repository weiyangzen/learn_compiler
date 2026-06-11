# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-hotkey-utilities.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-hotkey-utilities.c`
- Purpose: Lenovo “Super Hotkey Utility” extras driver exposing mic-mute and audio-mute LEDs via WMI.
- Important symbols: `LUD_WMI_METHOD_GUID`, `WMI_LUD_GET_SUPPORT`, `WMI_LUD_SET_FEATURE`, `struct wmi_led_args`, LED version constants, `lenovo_super_hotkey_wmi_led_init()`.
- Dependencies/integration: Uses WMI methods for capability/version probing and LED class devices for userspace control/triggers.
- Behavior details: Each LED is probed separately by querying a version selector through `GET_SUPPORT`; only exact expected version codes lead to LED registration. `brightness_set_blocking` emits a small packed argument to `SET_FEATURE`.
- Risks: Capability probing is strict; unexpected firmware versions silently disable support except for warning logs. ACPI return type handling only accepts integer support responses.
- Study notes: This is a feature-gated LED shim, not a hotkey event driver despite the name.
