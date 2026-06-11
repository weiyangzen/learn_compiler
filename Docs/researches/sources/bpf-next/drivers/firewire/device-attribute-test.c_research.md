# Research: sources/bpf-next/drivers/firewire/device-attribute-test.c

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/device-attribute-test.c`
- Purpose: KUnit coverage for FireWire device/unit sysfs attribute logic and modalias ID extraction, included directly into `core-device.c`.
- Important symbols: synthetic ROM fixtures `simple_avc_config_rom[]` and `legacy_avc_config_rom[]`; tests `device_attr_simple_avc()` and `device_attr_legacy_avc()`; suite `firewire-device-attribute`.
- Dependencies: internal static symbols from `core-device.c` such as `fw_device_type`, `fw_unit_type`, `show_immediate()`, `show_text_leaf()`, `config_rom_attributes`, and `get_modalias_ids()`, plus KUnit APIs.
- Integration role: validates the two config-ROM layout paths supported by `core-device.c`: straightforward root/unit descriptors and legacy AV/C vendor-directory layout. It directly exercises sysfs attribute show helpers rather than going through registered devices.
- Risks: because it is included textually, it depends on private static symbols and cannot be built standalone. The fixture `config_rom_length` fields are assigned `sizeof(array)` rather than explicit quadlet counts, so the tests only work because the exercised helpers do not use that field in the checked paths.
- Study notes: the tests explicitly document a Sony-like quirk indirectly via vendor/model descriptor expectations and verify that unit-level IDs merge information from root/vendor/unit directories as implemented by `get_modalias_ids()`.
