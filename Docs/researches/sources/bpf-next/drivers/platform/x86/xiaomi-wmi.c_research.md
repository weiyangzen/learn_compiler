# Research: sources/bpf-next/drivers/platform/x86/xiaomi-wmi.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/platform/x86/xiaomi-wmi.c`
Purpose: small WMI input driver for selected Xiaomi laptop hotkey GUIDs. Important symbols: GUID constants, `XIAOMI_DEVICE` helper macro, per-device state struct `xiaomi_wmi`, `xiaomi_wmi_probe`, `xiaomi_wmi_notify`, and `xiaomi_wmi_id_table`. Dependencies: WMI bus, input subsystem, device-managed allocation, mutexes, and input key codes. Integration role: each matching WMI GUID creates a separate `wmi_device`; probe allocates an input device that emits a press/release sequence whenever the WMI event fires. Risks: several GUID mappings are commented out, so supported keys are intentionally incomplete; `notify_new` ignores event payloads entirely; the key code comes from the `.context` pointer embedded in the ID table. Study notes: the driver is intentionally minimal and effectively turns opaque WMI notifications into fixed Linux key events.
