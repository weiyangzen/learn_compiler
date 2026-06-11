# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/Kconfig

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/Kconfig`
Single menu for AMD Sensor Fusion Hub HID support. `AMD_SFH_HID` is a tristate gated by `X86_64 || COMPILE_TEST`, `PCI`, and `X86`, with module name `amd-sfh`. Integration role is narrow: this is the config entry that enables the AMD MP2/SFH transport-to-HID bridge. Risk/study point: the help text ties support to Ryzen-family platforms, but actual feature split later depends on PCI ID and SFH version-specific codepaths.
