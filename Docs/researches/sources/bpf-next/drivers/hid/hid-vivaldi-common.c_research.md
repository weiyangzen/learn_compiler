# Research: sources/bpf-next/drivers/hid/hid-vivaldi-common.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-vivaldi-common.c`
Purpose: shared helpers for ChromeOS Vivaldi keyboards that expose function-row physical keymaps through HID feature reports and sysfs.

Important symbols/configuration: `vivaldi_feature_mapping()` looks for Google vendor feature usage `HID_USAGE_FN_ROW_PHYSMAP`, fetches the feature report with `hid_hw_raw_request()`, feeds it back through `hid_report_raw_event()`, and stores the selected physical mapping in `struct vivaldi_data`; sysfs support is provided by `function_row_physmap_show`, `vivaldi_is_visible()`, and exported `vivaldi_attribute_groups[]`.

Dependencies/integration: expects driver data at `hdev` to begin with `struct vivaldi_data` from `<linux/input/vivaldi-fmap.h>`; exported helpers are consumed by `hid-vivaldi.c` and potentially other Vivaldi-group drivers.

Risks: assumes only ordinal usages within `[1, VIVALDI_MAX_FUNCTION_ROW_KEYS]` matter; relies on subtle buffer handling for unnumbered reports because `hid_hw_raw_request()` prepends report ID 0. Study notes: this file is the feature/sysfs plumbing, not the device-binding layer.
