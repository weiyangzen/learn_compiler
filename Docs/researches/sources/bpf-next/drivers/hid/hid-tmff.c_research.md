# Research: sources/bpf-next/drivers/hid/hid-tmff.c

Source group: `group-001867-055fb9bb1f49`
Grouped report: `Docs/researches/groups/group-001867-055fb9bb1f49_research.md`

## `sources/bpf-next/drivers/hid/hid-tmff.c`
Purpose: adds force-feedback support for older ThrustMaster HID devices by locating a suitable HID output field and wiring it to Linux FF effect playback.

Important symbols/configuration: `tmff_device` holds the chosen output `report` and `ff_field`; `tmff_scale_u16()` and `tmff_scale_s8()` rescale Linux FF magnitudes into device logical ranges; `tmff_play()` handles `FF_CONSTANT` and `FF_RUMBLE`; `tmff_init()` scans output reports for usage `THRUSTMASTER_USAGE_FF`; compiled behavior depends on `CONFIG_THRUSTMASTER_FF`.

Dependencies/integration: built on HID output reports plus input force-feedback core (`input_ff_create_memless`, `hid_hw_request`). Device table uses `driver_data` to select supported effect bits (`ff_rumble` vs `ff_joystick`).

Risks: assumes the first matching output field is the FF actuator field; ignores duplicate or cross-report FF fields; no explicit cleanup path for allocated `tmff_device` after successful registration is visible here, so lifetime relies on memless FF/input teardown patterns elsewhere. Study notes: good example of legacy HID FF integration where report structure is inferred from usages rather than device-specific packets.
