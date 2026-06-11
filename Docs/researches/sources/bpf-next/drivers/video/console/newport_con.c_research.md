# Research: sources/bpf-next/drivers/video/console/newport_con.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/console/newport_con.c`
Purpose: SGI Newport console driver that renders text directly through Newport graphics hardware rather than a character-mode framebuffer. It manages MMIO drawing, palette init, cursor state, logo display, font uploads, and console scrolling.

Important symbols/config: global `npregs`, the `RENDER()` macro, `newport_reset()`, `newport_get_screensize()`, `newport_show_logo()`, per-console `font_data[]`, and `newport_con`. Probe is GIO-bus based, maps one Newport MMIO region, and takes over all consoles.

Dependencies/integration role: depends on Newport register definitions, GIO bus APIs, Linux logo/font helpers, and VT console interfaces. It is effectively a singleton device driver: if one console is already active, a second Newport is rejected with `-EBUSY`.

Risks/study notes: this file has extensive global mutable state and hand-coded MMIO sequencing, so races or ordering bugs are difficult to reason about. Scroll logic mixes hardware top-scan tricks with software redraw paths. Font lifetime is reference-counted manually across VCs, which is important if studying console font ABI.
