# Research: sources/bpf-next/drivers/staging/greybus/light.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/light.c`
- Purpose: Greybus lights driver exposing light channels as LED, flash LED, and optionally V4L2 flash subdevices.
- Important symbols: `struct gb_lights` -> `struct gb_light` -> `struct gb_channel` hierarchy; configuration fetch paths `gb_lights_get_count()`, `gb_lights_light_config()`, `gb_lights_channel_config()`; brightness/color/fade/flash control functions; event handler `gb_lights_request_handler()` supports dynamic reconfiguration.
- Configuration/protocol details: channels may advertise flags for multicolor, fading, blink, flash/torch/indicator modes; sysfs attribute groups are assembled per-channel; flash-capable channels pull extra intensity/timeout constraints and can be registered with both LED flash class and V4L2 flash APIs.
- Dependencies/integration: Greybus lights protocol, Linux LED core, flash LED class, optional V4L2 flash helper, runtime PM on bundle.
- Risks: channel naming and ownership are complex, especially torch attachment where two logical channels can share one `led_classdev`; partial registration failures can leave some channels configured but not registered until cleanup; many operations guard with `channel->releasing`, indicating disconnect races were an active concern.
- Study notes: the file mixes configuration discovery, Linux class registration, and live protocol control. Reading it in that order helps: discover -> register -> runtime ops -> event-driven reconfigure.
