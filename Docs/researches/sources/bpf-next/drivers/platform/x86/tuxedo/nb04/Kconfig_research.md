# Research: sources/bpf-next/drivers/platform/x86/tuxedo/nb04/Kconfig

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/Kconfig`
- Purpose/integration: defines `CONFIG_TUXEDO_NB04_WMI_AB`, the NB04 WMI driver exposing keyboard backlight control through a virtual HID LampArray.
- Key symbols/deps/risks: depends on `ACPI_WMI` and `HID`, builds module `tuxedo_nb04_wmi_ab`. Study note: the help text clearly scopes support to board vendor NB04 and to the WMI “AB” device.
