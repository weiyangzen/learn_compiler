# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-boe-th101mb31ig002-28a.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-th101mb31ig002-28a.c`
- Purpose: MIPI DSI LCD panel driver supporting two compatible panels (`boe,th101mb31ig002-28a` and `starry,er88577`) through `panel_desc` variants.
- Important symbols: `struct panel_desc` includes mode, DSI format/flags, init callback, and several timing-policy booleans/delays; `boe_th101mb31ig002_enable()` and `starry_er88577_init_cmd()` are distinct initialization sequences; orientation is read from DT and exposed through panel ops.
- Dependencies: single `power` regulator, `enable` GPIO, optional `reset` GPIO, MIPI DSI helpers, OF panel orientation, OF backlight.
- Integration role: provides a shared framework for closely related 800x1280 panels with different DSI command sequences and reset/LP11 requirements.
- Risks: `prepare()` may send a DSI NOP before reset if `lp11_before_reset` is set, so host behavior before panel reset is part of the ABI; long sequencing delays are descriptor-driven and easy to break if copied incorrectly.
- Study notes: this file is a strong example of how to factor timing/power-policy differences into data rather than duplicating driver bodies.
