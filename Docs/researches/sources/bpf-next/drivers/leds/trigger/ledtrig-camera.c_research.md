# Research: sources/bpf-next/drivers/leds/trigger/ledtrig-camera.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/trigger/ledtrig-camera.c`
- Purpose: Simple camera flash/torch trigger pair.
- Important symbols/config: `DEFINE_LED_TRIGGER(ledtrig_flash/torch)`, exported `ledtrig_flash_ctrl()` and `ledtrig_torch_ctrl()`.
- Dependencies/integration: drivers can call the exported helpers instead of managing LEDs directly; trigger names are `"flash"` and `"torch"`.
- Risks/study notes: intentionally minimal; only supports full-on/full-off events.
