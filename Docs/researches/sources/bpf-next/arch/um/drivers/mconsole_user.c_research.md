# Research: sources/bpf-next/arch/um/drivers/mconsole_user.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/mconsole_user.c`
Purpose: socket/protocol-side mconsole support shared into UML user-space context.

Important symbols/configuration: static `commands[]` table maps command strings to handlers and execution context; `mconsole_get_request()` receives and validates a packet, handles legacy version-0 clients, and parses the command; `mconsole_reply_len()` chunks replies; `mconsole_notify()` sends async notify packets over a lazily created datagram socket.

Dependencies/integration: called from the kernel-side IRQ handler and notification paths.

Risks/study notes: `mconsole_get_request()` replies on version mismatch but does not immediately return, so the rest of the command path still runs. That looks suspicious and could lead to double replies or unexpected handling. `notify_sock` creation is only loosely synchronized via `lock_notify()`/`unlock_notify()` around initialization, not around sends.
