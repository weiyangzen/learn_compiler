# Research: sources/bpf-next/drivers/watchdog/watchdog_hrtimer_pretimeout.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/watchdog_hrtimer_pretimeout.c`
- Purpose: software hrtimer-based pretimeout notification path for watchdogs lacking hardware pretimeout signaling.
- Important symbols/config: `watchdog_hrtimer_pretimeout()`, `watchdog_hrtimer_pretimeout_init()/start()/stop()`. `start()` arms a relative timer for `timeout - pretimeout` seconds.
- Dependencies/integration: uses `watchdog_core_data.pretimeout_timer`, `watchdog_notify_pretimeout()` from governor code, and `watchdog_pretimeout_invalid()` validation from the header/API layer.
- Risks: `watchdog_hrtimer_pretimeout_start()` currently starts the timer when `WDIOF_PRETIMEOUT` is *not* set and the pretimeout value is valid; that inversion is notable and worth checking against intended semantics. Software timer precision and cancellation ordering matter around restart/stop paths.
- Study notes: read this alongside `watchdog_dev.c` start/ping/stop sites and governor registration to understand when pretimeout delivery is hardware-backed versus framework-backed.
