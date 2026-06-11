# Research: sources/bpf-next/drivers/iio/position/iqs624-pos.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/position/iqs624-pos.c`
- Purpose/integration: platform IIO child driver for Azoteq IQS624/625 angular position devices, layered on the `iqs62x` MFD core and its notifier chain. It provides raw angle reads, angle scaling, and change events.
- Key symbols/config: `iqs624_pos_private` stores parent-core linkage, event-notifier state, a mutex, and the last angle/event-enable state. `iqs624_pos_angle_en()` programs different event masks for IQS624 vs IQS625; `iqs624_pos_notifier()` handles parent reset reinitialization and pushes `IIO_EV_TYPE_CHANGE` when the angle changes; `iqs624_pos_angle_get()` reads either degree output or interval output depending on product.
- Risks/study notes: event behavior differs materially between IQS624 and IQS625, so prod-num detection is not cosmetic. Since event re-enable after reset depends on the notifier path, debugging missed events should include parent-core reset handling, not just local sysfs state.
