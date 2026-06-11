# Research: sources/bpf-next/drivers/platform/x86/nvidia-wmi-ec-backlight.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/nvidia-wmi-ec-backlight.c`
- Purpose: Registers a firmware-priority backlight device backed by NVIDIA’s WMI EC brightness interface.
- Important symbols: `wmi_brightness_notify()`, `nvidia_wmi_ec_backlight_update_status()`, `..._get_brightness()`, `WMI_BRIGHTNESS_GUID`, `force` module parameter.
- Dependencies/integration: Uses the shared `nvidia-wmi-ec-backlight` platform-data ABI for method/argument enums and cooperates with ACPI video backlight selection via `acpi_backlight_nvidia_wmi_ec`.
- Behavior details: The helper marshals a `struct wmi_brightness_args` into `wmidev_evaluate_method()` and reuses the same buffer for input/output. Probe verifies backlight policy, queries max/current brightness, then registers a `BACKLIGHT_FIRMWARE` device.
- Risks: Force-loading bypasses the normal backlight-source arbitration. The helper trusts the firmware-mutated in-place args struct after the call. Only the brightness-level method is used here even though the ABI appears broader.
- Study notes: This is a narrow transport adapter from a WMI EC method set into the generic Linux backlight subsystem.
