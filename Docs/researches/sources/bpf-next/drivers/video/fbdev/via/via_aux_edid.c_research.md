# Research: sources/bpf-next/drivers/video/fbdev/via/via_aux_edid.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_aux_edid.c`
Purpose: generic EDID reader that converts monitor EDID into `fb_monspecs` and exposes preferred mode lookup. Important symbols: `query_edid()`, `get_preferred_mode()`, `cleanup()`, `via_aux_edid_probe()`. Dependencies/integration: uses `fb_edid_to_monspecs()` and `fb_destroy_modedb()`, and is always added even if currently disconnected so later consumers can still query the bus abstraction. Risks/study notes: validity check is weak (`version || revision`), and probe does not visibly refresh on hotplug; preferred-mode selection requires `FB_MISC_1ST_DETAIL`.
