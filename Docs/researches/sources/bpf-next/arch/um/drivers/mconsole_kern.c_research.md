# Research: sources/bpf-next/arch/um/drivers/mconsole_kern.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/mconsole_kern.c`
Purpose: kernel-side management console implementation. It handles the UNIX socket IRQ, command dispatch, `/proc` query forwarding, device hotplug/config/remove hooks, stop/go control, panic/boot notifications, and console streaming back to mconsole clients.

Important symbols/configuration: `mconsole_interrupt()` routes interrupt-context or deferred-process-context commands; `mconsole_stop()` blocks UML until a `go` arrives; `mconsole_register_dev()` and `mconsole_find_dev()` back dynamic device config APIs; the `mem` pseudo-device supports memory hotplug/unplug; `with_console()` temporarily registers a client for streamed console output; init paths mount proc, create the socket, optionally notify external listeners, and register panic notifiers.

Dependencies/integration: uses `mconsole_user.c` for packet parsing/reply/send logic, `line`/`ubd`/`vector` devices for config/remove hooks, `os_create_unix_socket`, and Linux proc/fs/console infrastructure.

Risks/study notes: `mc_requests` is manipulated with local IRQ masking rather than a dedicated lock, relying on UML’s execution model. `mconsole_stop()` performs a blocking command loop on the socket fd and special-cases `sysrq`; that path is subtle and stateful. Memory hotplug bookkeeping (`unplugged_pages`, `unplug_index`) is custom and worth careful review if modified.
