# Research: sources/bpf-next/drivers/iio/position/Kconfig

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/position/Kconfig`
- Purpose/integration: Kconfig menu for linear/angular position sensors in this subset.
- Key symbols/config: `IQS624_POS` builds the Azoteq angle driver and depends on the `MFD_IQS62X` core or `COMPILE_TEST`; `HID_SENSOR_CUSTOM_INTEL_HINGE` enables the Intel custom HID hinge-angle driver and selects buffer/trigger HID helpers.
- Risks/study notes: the two entries represent very different stacks: one is an MFD child, the other a HID hub client.
