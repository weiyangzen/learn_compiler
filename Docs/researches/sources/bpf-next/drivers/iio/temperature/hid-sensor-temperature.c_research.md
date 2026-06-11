# Research: sources/bpf-next/drivers/iio/temperature/hid-sensor-temperature.c

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/temperature/hid-sensor-temperature.c`
- Purpose: HID sensor-hub backed IIO temperature driver that converts HID report descriptors into an IIO temperature channel with buffered capture and trigger support.
- Important symbols/config: `temperature_state` stores HID common attributes, parsed report metadata, scaling, offset, and a scan buffer; `temperature_adjust_channel_bit_mask()` adapts IIO scan type to report size.
- Dependencies/integration: tightly coupled to HID sensor-hub helpers and the shared HID IIO trigger infrastructure in `../common/hid-sensors/hid-sensor-trigger.h`; uses platform device IDs of the form `HID-SENSOR-200033`.
- Risks/study notes: raw reads temporarily power the sensor on/off around synchronous fetches; capture path blindly casts sample payload to `s32`, so descriptor-derived size correctness matters; the driver relies on HID helper routines for sampling frequency and hysteresis semantics.
