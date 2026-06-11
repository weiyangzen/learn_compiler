# Research: sources/bpf-next/drivers/hid/hid-vivaldi.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-vivaldi.c`
Purpose: generic binder for devices in HID group `HID_GROUP_VIVALDI`, allocating `struct vivaldi_data`, starting HID, and wiring in the shared feature-mapping/sysfs helpers.

Important symbols/configuration: `vivaldi_probe()` allocates `struct vivaldi_data`, stores it as driver data, parses HID, and starts hardware; driver table matches any bus/vendor/product within the Vivaldi HID group; `feature_mapping = vivaldi_feature_mapping` and `.driver.dev_groups = vivaldi_attribute_groups` attach the shared behavior.

Dependencies/integration: depends almost entirely on `hid-vivaldi-common.*` and `<linux/input/vivaldi-fmap.h>` definitions.

Risks: no device-specific quirks here, so any model-specific issues must be solved by grouping or by other Vivaldi drivers. Study notes: this is the thin integration layer that makes the common helper active.
