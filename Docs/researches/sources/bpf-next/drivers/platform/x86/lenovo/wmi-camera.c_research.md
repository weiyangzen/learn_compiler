# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-camera.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-camera.c`
- Purpose: Lenovo WMI event driver that exposes the camera shutter state as an input switch (`SW_CAMERA_LENS_COVER`).
- Important symbols: `WMI_LENOVO_CAMERABUTTON_EVENT_GUID`, `struct lenovo_wmi_priv`, `camera_shutter_input_setup()`, `lenovo_wmi_notify()`. Camera mode is treated as `0=closed`, `1=open`.
- Dependencies/integration: Uses the WMI bus for event delivery and the input subsystem for userspace-visible switch events. Probe only allocates state; the input device is created lazily on first valid notification.
- Behavior details: `lenovo_wmi_notify()` validates ACPI buffer shape, serializes with `notify_lock`, initializes the input device if missing, then reports switch state with `input_report_switch()` and `input_sync()`.
- Risks: Initial state depends entirely on first event; probe does not query firmware. Cleanup mixes `input_free_device()` on registration failure and `input_unregister_device()` on remove, so lifecycle correctness depends on `idev` only being non-NULL after successful registration.
- Study notes: The switch polarity is inverted relative to `camera_mode` (`SW_CAMERA_LENS_COVER=1` when camera is closed), which is easy to miss.
