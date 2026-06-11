# Research: sources/binutils-gdb/sim/ppc/main.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/main.c`
- Purpose: standalone `run` front-end for psim: parses options, creates the simulator, initializes stack/environment, runs, and reports termination.
- Important symbols: global `simulation`; host I/O shims (`sim_io_*`), `error`, `zalloc`, SIGINT handler `cntrl_c`, and `main`.
- Dependencies: `psim.h`, `options.h`, `device.h`, `events.h`, BFD/sim headers, host stdio/unistd/fcntl/signal APIs, and `environ`.
- Integration role: executable entry point used by `%C%_run`; also provides host service hooks consumed elsewhere in psim (`sim_io_read_stdin`, `sim_io_error`, etc.).
- Risks/study notes: `CURRENT_STDIO` selects between stdio and raw FD I/O, with nonblocking stdin only in the raw path; `error` exits the process directly after optional trace dump; this file doubles as both launcher and host-runtime shim layer, so it is more than a trivial `main()`.
