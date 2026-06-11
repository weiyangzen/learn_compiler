# Research: sources/bpf-next/drivers/platform/x86/x86-android-tablets/Kconfig

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/Kconfig`
- Purpose/integration: defines `CONFIG_X86_ANDROID_TABLETS`, the generic fixup driver family for x86 tablets shipped with Android and broken DSDTs.
- Key symbols/deps/risks: depends on I2C/SPI/SERDEV/GPIOLIB/PMIC opregion/ACPI/EFI/PCI and selects LED/power-supply support. The help text explains the core design: instantiate devices and properties in kernel space because firmware descriptions are incomplete or wrong.
