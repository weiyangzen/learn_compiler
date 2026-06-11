# Research: sources/bpf-next/tools/thermal/tmon/tmon.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/thermal/tmon/tmon.c`
- Purpose: `tmon` entrypoint. Parses CLI, requires root, initializes syslog/TUI/thermal controller, spawns the input thread, and runs the periodic sample/control loop.
- Important symbols/config: global knobs like `ticktime`, `no_control`, `target_temp_user`, `ctrl_cdev`, `target_thermal_zone`, `tmon_exit`; logging via `TMON_LOG_FILE`; `start_daemon_mode()` daemonizes and disables TUI.
- Dependencies/integration: drives external thermal/TUI subsystems through `probe_thermal_sysfs()`, `update_thermal_data()`, `controller_handler()`, `handle_tui_events()`, `set_ctrl_state()`, and ncurses lifecycle calls.
- Risks/study notes: `opts[]` omits long option `zone` even though `-z` exists in `getopt_long`; `tmon_cleanup()` always exits with status `1`; `SIGKILL` case in handler is unreachable; `ticktime` is `unsigned long` but parsed with `strtod`; daemon mode closes stdio after a fixed `sleep(10)`.
