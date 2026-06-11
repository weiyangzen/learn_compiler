# Research: sources/binutils-gdb/readline/readline/examples/rlevent.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/rlevent.c`
Purpose: blocking `readline()` example that uses `rl_event_hook` for periodic work while waiting for input.

Important symbols/configuration:
- Same option surface as `rl.c`: `-p`, `-u`, `-d`, `-n`.
- `event_hook()` prints `"ding!\n"` and sleeps one second.
- Sets `rl_event_hook = event_hook` before calling `readline(prompt)`.

Dependencies:
- Readline/history plus `sleep`, `fstat`, `fdopen`, locale APIs.

Integration role:
- Shows the simpler “hook during blocking readline” extension point as an alternative to the callback API.

Risks:
- Like `rl.c`, does not check `fdopen` and leaks the returned line on successful exit.
- `event_hook` writes to `stderr` and sleeps, so it visibly perturbs the interactive UX.
- Numeric parsing again uses `atoi`.

Study notes:
- Compare with `rl-callbacktest.c`: this file keeps `readline()` in control and injects work via a hook rather than an external event loop.
