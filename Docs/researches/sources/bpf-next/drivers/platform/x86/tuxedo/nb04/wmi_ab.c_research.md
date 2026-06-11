# Research: sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_ab.c

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_ab.c`
- Purpose/integration: main TUXEDO NB04 driver. It binds a WMI GUID, gates loading further by a tested-device DMI table, allocates a virtual HID device, publishes a hand-written LampArray HID report descriptor, and translates HID LampArray feature reports into TUXEDO WMI keyboard-lighting method calls.
- Key symbols/deps: `tux_report_descriptor` defines the virtual ABI; `sirius_16_ansii_kbl_map[]` and `sirius_16_iso_kbl_map[]` map HID key usages to 3D lamp positions; `tux_ll_driver` implements `start/parse/raw_request`; `handle_lamp_*` routines serve HID GET/SET feature reports; WMI calls are delegated to `tux_wmi_xx_8in_80out()` and `tux_wmi_xx_496in_80out()`.
- Risks/study notes: the HID emulation is very manual and easy to get wrong. Two notable correctness risks visible here are missing bounds validation on `rep->lamp_count` in `handle_lamp_multi_update_report()` and the check `rep->lamp_id[i] > driver_data->lamp_count`, which appears to accept `lamp_id == lamp_count` and then index past the map. More broadly, descriptor sizes, guessed timing/geometry constants, and per-layout hardcoded maps are ABI-sensitive and should be reviewed together with Windows/HID expectations.
