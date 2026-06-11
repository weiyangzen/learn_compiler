# Research: sources/bpf-next/tools/thermal/tmon/tui.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/thermal/tmon/tui.c`
- Purpose: ncurses/panel-based TUI for thermal zones, cooling devices, tunables, and live control state.
- Important symbols/config: windows/panels (`title_bar_window`, `cooling_device_window`, `dialogue_panel`), `tui_disabled`, status slots, `diag_dev_rows()`, event loop `handle_tui_events()`.
- Dependencies/integration: reads shared thermal model from `ptdata`, `trec`, `p_param`, `target_thermal_zone`, `ctrl_cdev`; writes control changes through `sysfs_set_ulong()` and updates shared `dialogue_on`/`tmon_exit`.
- Risks/study notes: UI thread uses ncurses concurrently with main loop under only partial locking; `draw_hbar()` hardcodes the closing bracket position with `MAX_DISP_TEMP+TDATA_LEFT`; formatting/layout assumes modest counts and terminal geometry; `%C` formatting in dialogue text is non-portable/dated.
