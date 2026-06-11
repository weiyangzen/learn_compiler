# Research: sources/bpf-next/arch/um/drivers/port_user.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/port_user.c`
Purpose: host-side implementation of `port:` channels and the telnet helper launch path.

Important symbols/configuration: `port_init()` parses `:PORT`, acquires kernel-side per-port state, and stores raw-mode preference; `port_open()` waits for an incoming connection and optionally switches it to raw mode; `port_listen_fd()` creates a nonblocking TCP listener; `port_connection()` accepts a connection and spawns `in.telnetd -L <port-helper>` with a socketpair/pipe for fd passing.

Dependencies/integration: paired with `port_kern.c`; depends on `UML_PORT_HELPER` env override and `OS_LIB_PATH "/uml/port-helper"` default.

Risks/study notes: the runtime depends on external helper binaries being installed and executable. `port_close()` does not restore saved termios when raw mode was enabled, unlike `fd_close()`.
