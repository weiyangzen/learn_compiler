# Research: sources/bpf-next/drivers/hid/hid-wiimote-debug.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-wiimote-debug.c`
- Purpose: Debugfs support for wiimote devices, exposing EEPROM reads and current/forced DRM mode.
- Important symbols: `struct wiimote_debug` stores per-device debugfs entries; `wiidebug_eeprom_read()` performs synchronized EEPROM reads through the core command path; `wiidebug_drm_show()/write()` inspects or overrides `state.drm`; `wiidebug_drmmap[]` gives string names for report modes.
- Dependencies: Depends directly on `hid-wiimote.h` command helpers/macros, `wdata->state.lock`, and HID debug directories (`hdev->debug_dir`).
- Integration role: Optional developer-facing instrumentation. `wiidebug_init()` is called by core probe and stores the debug object on `wdata->debug`; `wiidebug_deinit()` removes files during teardown.
- Risks: `wiidebug_drm_write()` clears/sets `WIIPROTO_FLAG_DRM_LOCKED` under `state.lock` and immediately queues a mode change, so forced modes can desynchronize expectations in the higher-level auto-selection logic. EEPROM access reads small chunks and reuses shared synchronous-command state, so misuse can contend with normal protocol operations.
- Study notes: Good entry point for understanding the driver’s command protocol because it exercises `RMEM`/EEPROM flow and DRM locking without introducing extra parsing logic.
