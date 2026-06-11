# Research: sources/bpf-next/drivers/input/joystick/adi.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/adi.c`
- Purpose: Logitech ADI family driver for digital joysticks/gamepads on the legacy gameport, including dual-stream packet capture and per-device protocol decoding.
- Important symbols/config: `struct adi` stores decoded device capabilities (`buttons`, `axes10`, `axes8`, `hats`, `pad`, `id`, `length`); static tables map device IDs to names, axes, and key layouts; `adi_id_decode()` parses the identification packet and derives packet shape.
- Dependencies/integration: uses raw `gameport` timing/polling, input core, and per-device open/close callbacks to start/stop polling. Supports up to two devices per port through `struct adi_port`.
- Risks/study notes: highly timing-sensitive bit capture under disabled IRQs; several `printk` warnings indicate partial protocol support only; center/range calibration is derived from initial reads, so bad startup samples can skew `input_set_abs_params()`.
