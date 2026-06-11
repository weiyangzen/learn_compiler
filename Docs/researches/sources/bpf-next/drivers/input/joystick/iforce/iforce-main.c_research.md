# Research: sources/bpf-next/drivers/input/joystick/iforce/iforce-main.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-main.c`
- Purpose: core device initialization, capability setup, and FF lifecycle glue shared by USB and serial I-Force transports.
- Important symbols/config: static `iforce_device[]` table maps vendor/product IDs to button/axis/FF layouts; `iforce_upload_effect()`, `iforce_erase_effect()`, `iforce_playback()`, `iforce_set_gain()`, `iforce_set_autocenter()` connect the input FF API to device commands; `iforce_init_device()` queries device info packets and registers the input device.
- Dependencies/integration: called by transport-specific probe/connect code after `xport_ops` is set; uses waitqueue/spinlock/mutex initialized here and shared with packet/xmit code.
- Risks/study notes: transport readiness is determined by repeatedly querying ID packet `'O'`; effect ownership/update flags are bit-level state machines and central to concurrency; axes `ABS_X/Y/WHEEL` are also marked in `ffbit`, which is specific to force-feedback axis selection semantics.
