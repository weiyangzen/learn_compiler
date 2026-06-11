# Research: sources/bpf-next/drivers/iio/orientation/hid-sensor-rotation.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/orientation/hid-sensor-rotation.c`
- Purpose/integration: HID sensor-hub IIO driver for quaternion-based device/relative/geomagnetic rotation sensors, exposing one `IIO_ROT` quaternion channel and timestamped buffered samples.
- Key symbols/config: `dev_rot_state` stores one HID quaternion descriptor and a scan buffer containing four quaternion elements plus two timestamps; `dev_rot_read_raw()` uses `read_raw_multi` to return four-component raw data; `dev_rot_proc_event()` intentionally duplicates the timestamp in two locations to preserve userspace compatibility with an older broken ABI layout.
- Risks/study notes: the ABI-compat duplicate timestamp is the standout design point and should not be removed casually. `dev_rot_capture_sample()` uses a heuristic on `raw_len` to distinguish 16-bit from larger quaternion payloads; that logic is compact but brittle if future HID descriptors encode quaternions differently.
