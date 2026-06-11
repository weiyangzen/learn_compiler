# Research: sources/bpf-next/drivers/platform/x86/intel/atomisp2/led.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/atomisp2/led.c`
- Purpose: DMI-matched platform shim that instantiates a `leds-gpio` device for AtomISP2 camera LEDs and forces them off at boot.
- Important symbols: `atomisp2_led_systems[]` DMI table, `gpiod_lookup_table` entries for ASUS models, `platform_device_register_resndata()` for `"leds-gpio"`.
- Dependencies/integration: DMI, GPIO lookup tables, LED subsystem, platform device creation; soft dependency on `asus_nb_wmi` so this loads after firmware turns the LED on.
- Risks/study notes: hardcoded GPIO mappings mean support is limited to listed systems; failed platform-device registration leaves only lookup removal cleanup path.
