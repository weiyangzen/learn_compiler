# Research: sources/bpf-next/tools/testing/selftests/watchdog/watchdog-test.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/watchdog/watchdog-test.c`
- Purpose: command-line exerciser for Linux watchdog device ioctls, status reporting, timeout/pretimeout controls, and keepalive behavior.
- Important symbols/config: global `fd`; magic-close byte `v = 'V'`; option tables `sopts`/`lopts`; feature/boot-status lookup tables `wdiof_status` and `wdiof_bootstatus`; `DEFAULT_PING_RATE`.
- Dependencies: Linux watchdog UAPI from `<linux/watchdog.h>`, writable watchdog device (default `/dev/watchdog`), root privileges for many operations.
- Integration role: validates that the opened file is a watchdog via `WDIOC_GETSUPPORT`, then executes requested ioctls in left-to-right order; absent one-shot options, it enters an infinite keepalive loop with signal handlers attempting magic close on exit.
- Risks: opens with `O_WRONLY`, so any driver requiring different access semantics will fail; `signal(SIGKILL, term)` is ineffective; mixed use of `WDIOF_*` and `WDIOS_*` values in `print_status()` assumes these bits can be interpreted uniformly; returns `0` even after many ioctl failures unless open/validation fails.
- Study notes: tool is closer to a manual conformance exerciser than an assertion-heavy test; “success” mostly means “operation issued and output printed.”
