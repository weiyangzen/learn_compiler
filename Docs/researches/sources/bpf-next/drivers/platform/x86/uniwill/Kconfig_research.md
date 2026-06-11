# Research: sources/bpf-next/drivers/platform/x86/uniwill/Kconfig

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/uniwill/Kconfig`
- Purpose/integration: creates the Uniwill submenu and the `CONFIG_UNIWILL_LAPTOP` driver option.
- Key symbols/deps/risks: `UNIWILL_LAPTOP` depends on ACPI/WMI/battery/hwmon/input/multicolor LED/DMI and selects `REGMAP` and `INPUT_SPARSEKMAP`. Study note: the symbol covers many OEM laptops built by Uniwill, not just TUXEDO-branded systems.
