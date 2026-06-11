# Research: sources/bpf-next/include/media/v4l2-device.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-device.h`
- Purpose/integration: device-level container for bridge drivers. `struct v4l2_device` binds a parent `struct device`, optional `media_device`, shared control/prio state, and the registered subdevice list; the header also provides subdevice registration and fan-out call macros.
- Key symbols/deps: `v4l2_device_register()/unregister()/disconnect()`, subdev registration helpers, and `v4l2_device_supports_requests()` expose lifecycle and capability checks. Macros such as `v4l2_device_call_all`, `..._until_err`, and `..._has_op` iterate subdev op tables grouped by `grp_id`.
- Risks/study notes: the call macros assume subdev list stability while iterating; adding/removing subdevs concurrently is unsafe. Error folding treats `-ENOIOCTLCMD` specially as “not implemented”, so study that convention before interpreting call-chain results.
