# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_abm_lcd.h

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_abm_lcd.h`
Purpose: declares the LCD-specific DMUB ABM operations used by the wrapper layer. Dependencies are minimal: `abm.h`, `dc_context` via forward use, and opaque `struct abm_save_restore`. Integration role: separates generic ABM gating from the command-emission/backend implementation. Study note: the API surface mirrors DMUB commands closely, which makes it a good map when correlating firmware command definitions with host-side callers.
