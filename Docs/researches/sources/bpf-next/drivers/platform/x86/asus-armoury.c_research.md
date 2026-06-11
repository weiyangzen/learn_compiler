# Research: sources/bpf-next/drivers/platform/x86/asus-armoury.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/asus-armoury.c`
- Purpose: exposes ASUS Armoury/firmware WMI controls through the `firmware_attributes` sysfs class, including power tunables, mux modes, mini-LED mode, eGPU/dGPU toggles, charge/boot/panel settings, and reboot-required signaling.
- Important symbols: global state `asus_armoury`; WMI wrappers `armoury_has_devstate()`, `armoury_get_devstate()`, `armoury_set_devstate()`; sysfs creation in `asus_fw_attr_add()`; DMI-tuned power defaults in `init_rog_tunables()`; per-feature custom handlers such as `egpu_enable_current_value_store()` and `gpu_mux_mode_current_value_store()`.
- Dependencies: ASUS WMI methods from `<linux/platform_data/x86/asus-wmi.h>`, the local macro/header layer in `asus-armoury.h`, `firmware_attributes_class`, DMI, power-supply AC/DC detection, PCI rescan helpers.
- Integration role: this is the newer ASUS firmware-control interface. It translates supported WMI device IDs into structured sysfs attribute groups and augments some writes with policy checks, reboot notifications, mutex protection, or platform-specific bounds.
- Risks: several controls are safety-critical and only lightly guarded; the implementation is highly stateful and global; visible mini-LED handling looks wrong in two places: `mini_led_mode_current_value_show()` overwrites `mode` with `FIELD_GET(..., 0)`, and the store path validates/sends the user index instead of the mapped firmware value, so the enum-to-WMI mapping appears broken.
- Study notes: power tunables are AC/DC aware through `get_current_tunables()`. Attribute groups are only created if the WMI method exists, and power-related groups are further filtered by per-model max limits from the header’s DMI table.
