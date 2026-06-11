# Research: sources/bpf-next/drivers/media/radio/radio-shark.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-shark.c`
- Purpose: USB driver for Griffin radioSHARK, using the generic TEA575x helper for tuning and optional LED-class integration for device LEDs.
- Key symbols/config: `shark_write_val()`/`shark_read_val()` map TEA575x state to USB interrupt messages, `shark_led_work()` batches LED updates, `SHARK_USE_LEDS` conditionally compiles LED support, and the USB ID match includes `bcdDevice` to distinguish radioSHARK from radioSHARK2.
- Dependencies/integration: depends on `snd_tea575x`, USB interrupt endpoints `0x83/0x05`, V4L2 core, and optionally `led_classdev`.
- Risks/study notes: stereo status is inferred rather than read because the device cannot report the mono/stereo pin; LED control and tuner control share the same USB buffer and device, so serialized access assumptions matter.
