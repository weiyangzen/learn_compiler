# Research: sources/bpf-next/drivers/platform/x86/acer-wmi.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/x86/acer-wmi.c`
- Purpose: large multi-function Acer/Gateway/Packard Bell WMI driver covering rfkill, backlight, mail LED, hotkeys, accelerometer, gaming/turbo features, platform profile, and hwmon on supported models.
- Important symbols/config: multiple firmware interfaces (`AMW0`, `WMID`, `WMID_v2`, gaming `WMID_GUID4`), huge DMI quirk tables, module params (`mailled`, `brightness`, `threeg`, `force_series`, `force_caps`, `ec_raw_mode`, `cycle_gaming_thermal_profile`, `predator_v4`), and capability bitmask `ACER_CAP_*`.
- Integration role: chooses one firmware interface at init based on available WMI GUIDs and DMI quirks, optionally enables special EC/Launch Manager modes, installs a WMI notify handler (`ACERWMID_EVENT_GUID`), then registers a platform device/driver pair to expose LED/backlight/rfkill/platform-profile/hwmon integration.
- Dependencies: WMI core exported APIs, ACPI EC and video, input/sparse-keymap, rfkill, backlight, LED, hwmon, debugfs, `platform_profile`. Gaming and Predator v4 paths heavily use packed bitfield protocols over WMI methods.
- Risks: behavior is highly quirk- and firmware-dependent; several paths accept mixed ACPI return shapes (buffer vs integer) and translate weakly typed firmware data. Global singleton state (`interface`, rfkill devices, input devices, debugfs root) means the driver assumes one active Acer WMI context. Some control paths are best-effort and log warnings while continuing, which can leave partially enabled features.
- Study notes: read in layers: interface detection/init, generic `get_u32`/`set_u32`, event handling, then optional subsystems (rfkill/backlight/LED, Predator gaming, hwmon). The DMI and GUID gating logic is central: most of the driver is capability-driven once `interface->capability` is established.
