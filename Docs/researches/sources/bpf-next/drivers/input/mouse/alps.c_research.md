# Research: sources/bpf-next/drivers/input/mouse/alps.c

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/alps.c`
- Purpose: Full PS/2 ALPS touchpad protocol implementation, covering detection, protocol selection, hardware init, packet parsing, multitouch decoding, DualPoint trackstick support, passthrough PS/2 handling, reconnect/disconnect, and input-device registration.
- Important symbols/configuration: `alps_model_data[]` maps legacy signatures to `struct alps_protocol_info`; `alps_set_protocol()` is the central version switchboard for V1/V8 setup; packet handlers are split by generation (`alps_process_packet_v1_v2`, `_v3`, `_v4`, `_v6`, `_v7`, `_ss4_v2`); command/register access is abstracted by nibble tables (`alps_v3_nibble_commands`, etc.) plus `alps_command_mode_*`; `ALPS_*` flags drive features like DualPoint, interleaved PS/2, buttonpad, wheel, four-button layouts.
- Dependencies: Tight coupling to `psmouse` core (`psmouse->packet`, protocol hooks, reconnect/disconnect, `ps2_command()`), Linux input/MT APIs, DMI quirks, timers, workqueues, and trackpoint helpers. Header contracts come from `alps.h`, `psmouse.h`, `trackpoint.h`.
- Integration role: `alps_detect()` performs signature probing and rejects CS19 trackpoint-only devices so `trackpoint.c` can bind instead; `alps_init()` mutates the default `psmouse` relative device into an absolute/MT touchpad and may register secondary devices for trackstick (`dev2`) and passthrough PS/2 mouse (`dev3`).
- Risks: Extremely stateful protocol handling; many magic command sequences and per-generation packet formats mean regressions are easy when touching shared helpers. Multi-packet assembly, interleaved PS/2 recovery, and command-mode exit paths are especially failure-prone because a bad state can leave hardware unusable until reset/reboot.
- Study notes: Read in this order: protocol tables/flags, `alps_identify()`, `alps_set_protocol()`, generation-specific `hw_init`, then packet decode/report paths. The visible file also documents several empirical hardware quirks inline, which are important because behavior is not purely spec-driven.
