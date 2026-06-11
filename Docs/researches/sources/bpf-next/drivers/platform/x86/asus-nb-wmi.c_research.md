# Research: sources/bpf-next/drivers/platform/x86/asus-nb-wmi.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/asus-nb-wmi.c`
- Purpose: ASUS notebook WMI hotkey frontend layered on the shared `asus-wmi` core, with DMI-driven quirks for key handling, backlight behavior, tablet mode detection, and WAPF configuration.
- Important symbols: `quirk_entry` instances and the `asus_quirks[]` DMI table; `asus_nb_wmi_quirks()` for quirk selection and module-param overrides; hotkey map `asus_nb_wmi_keymap`; PS/2 filter `asus_i8042_filter()`; event post-filter `asus_nb_wmi_key_filter()`; exported driver descriptor `asus_nb_wmi_driver`.
- Dependencies: local `asus-wmi.h` core API, DMI, sparse-keymap/input, ACPI video brightness policy, i8042 keyboard stream filtering.
- Integration role: this file does not talk to firmware directly; it configures the generic ASUS WMI framework with the right GUID, keymap, quirk table, and event filters for notebook models.
- Risks: behavior is heavily DMI-special-cased and controlled through mutable globals (`quirks`, `atkbd_reports_vol_keys`); the i8042 filter keeps static extended-key state rather than per-device state; incorrect quirk selection would change hotkey semantics or suppress events.
- Study notes: key filtering deliberately suppresses duplicate brightness or volume events when ACPI video / AT keyboard already reports them. The module parameters `wapf` and `tablet_mode_sw` override DMI defaults late in quirk setup.
