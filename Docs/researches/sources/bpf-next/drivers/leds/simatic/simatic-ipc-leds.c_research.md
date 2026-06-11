# Research: sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds.c`
- Purpose: Direct I/O-port LED driver for older Simatic IPCs with LEDs controlled through port `0x404E`.
- Important symbols/config: `SIMATIC_IPC_LED_PORT_BASE`, `simatic_ipc_leds_io[]` masks/names, `simatic_ipc_led_set_io()`/`_get_io()`, `reg_lock`.
- Dependencies/integration: only supports `SIMATIC_IPC_DEVICE_227D` and `SIMATIC_IPC_DEVICE_427E`; registers plain LED class devices from platform data.
- Risks/study notes: LED bit definitions are active-low; probe mutates the static mask table with `swab16()` for 227D, so repeated probing would re-swap entries unless only one instance ever exists.
