# Research: sources/bpf-next/arch/um/drivers/harddog_kern.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/harddog_kern.c`
Purpose: kernel-side `/dev/watchdog` miscdevice for UML, delegating real timeout enforcement to a host helper process.

Important symbols/configuration: singleton state via `timer_alive`, `harddog_in_fd`, `harddog_out_fd`; `harddog_open()` enforces one opener and starts the helper; `harddog_write()` and `WDIOC_KEEPALIVE` call `ping_watchdog`; `harddog_ioctl()` exposes only a small watchdog ioctl subset.

Dependencies/integration: optionally asks `mconsole_notify_socket()` for a socket to pass to the helper, and uses `start_watchdog`/`stop_watchdog`/`ping_watchdog` from host-side code.

Risks/study notes: no timeout-setting or disable-magic semantics beyond open/close are implemented. `WDIOC_SETTIMEOUT` is advertised in `ident.options` but there is no handler, which is a potential interface inconsistency.
