# Research: sources/bpf-next/drivers/input/joystick/adc-joystick.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/adc-joystick.c`
- Purpose: generic ADC-backed joystick driver that exposes ADC channels as `EV_ABS` axes via the input subsystem, using either periodic polling or IIO callback buffers.
- Important symbols/config: `struct adc_joystick`, flexible `axes[]`, `adc_joystick_set_axes()` parses child firmware nodes with `reg`, `linux,code`, `abs-range`, optional `abs-fuzz`/`abs-flat`; `poll-interval` decides polling vs buffered mode.
- Dependencies/integration: depends on IIO consumer APIs, platform device/property APIs, and input core. OF match is `"adc-joystick"`. Buffered path requires equal channel storage size and only supports 8/16-bit samples.
- Risks/study notes: inversion is driven by reversed `abs-range`; buffered decode assumes all channels share storage width and only handles `storagebits <= 16`; `adc_joystick_invert()` is called with loop index `i` rather than axis code, so correctness depends on input core min/max lookup for that value matching expectations.
