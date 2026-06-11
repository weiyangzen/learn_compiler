# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e88a0-ams427ap24.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e88a0-ams427ap24.c`
- Purpose: Samsung AMS427AP24 panel driver with S6E88A0 controller, implementing detailed brightness-to-candela mapping using AID, ELVSS, and gamma tables rather than plain DCS brightness.
- Important symbols/config: large assets `s6e88a0_ams427ap24_br_to_cd`, `aid`, `elvss`, and `gamma`; `set_brightness()` maps 0..255 brightness to a candela enum, derives vendor payloads (`b2`, `b6`, `ca`), unlocks level-1 commands, pushes AID/ACL/ELVSS/gamma, then triggers update via `0xf7`; optional `flip-horizontal` device property affects init via register `0xcb`.
- Dependencies/integration/risks: integrates through 2-lane RGB888 DSI, two regulators, reset GPIO, and a raw backlight device. The brightness mapping logic is dense but explicit; it is the key study area. Because initialization calls `set_brightness()` during panel-on, backlight table correctness is required even for boot/default display bring-up.
