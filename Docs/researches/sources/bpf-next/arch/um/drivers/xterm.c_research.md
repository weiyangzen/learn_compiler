# Research: sources/bpf-next/arch/um/drivers/xterm.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/xterm.c`
- Purpose: user-side implementation of the UML `xterm` channel backend.
- Important symbols: `struct xterm_chan`, `xterm_init()`, `xterm_open()`, `xterm_close()`, global setup variables `terminal_emulator`, `title_switch`, `exec_switch`, and exported `xterm_ops`.
- Dependencies/integration: launches `port-helper` via `run_helper()`, creates a Unix socket for FD passing, and depends on `xterm_fd()` from `xterm_kern.c` to receive the connected terminal FD.
- Risks/study notes: setup is environment-sensitive (`DISPLAY`/`WAYLAND_DISPLAY` required); `xterm_open()` uses a temporary pathname/socket handoff and kills helper processes on cleanup; titles are formatted from `opts->xterm_title`, so malformed format strings would be problematic.
