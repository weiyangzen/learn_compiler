# Research: sources/bpf-next/drivers/input/joystick/grip.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/grip.c`
- Purpose: driver for Gravis/Kensington GrIP protocol devices, supporting multiple wire protocols/modes (`GPP`, `BD`, `XT`, `DC`) and up to two devices per port.
- Important symbols/config: mode-specific button/axis tables (`grip_btn_*`, `grip_abs_*`), `grip_gpp_read_packet()`, `grip_xt_read_packet()`, and `grip_poll()` which decodes per-mode packet formats.
- Dependencies/integration: raw gameport polling, input devices per detected half-port, per-mode range setup based on central/analog axis counts (`grip_cen`, `grip_anx`).
- Risks/study notes: connect-time mode detection is heuristic and packet-based; `grip_poll()` increments `reads` per device, not per poll cycle; mode tables encode a lot of behavior implicitly and are the first place to inspect for layout changes.
