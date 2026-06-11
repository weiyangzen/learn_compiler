# Research: sources/bpf-next/drivers/tty/nozomi.c

Source group: `group-003375-e9bd835b757b`
Grouped report: `Docs/researches/groups/group-003375-e9bd835b757b_research.md`

## `sources/bpf-next/drivers/tty/nozomi.c`
PCI tty driver for Option “Nozomi” HSDPA cards. It exposes several tty ports backed by shared-memory mailboxes and interrupt-driven flow control rather than a line discipline.

Important symbols and configuration:
- `struct nozomi` is per-card state: MMIO base/registers, parsed card config table, interrupt mask (`last_ier`), shared send buffer, per-port state, and open-tty count.
- `struct port` wraps one logical channel: `tty_port`, modem control state (`ctrl_ul` / `ctrl_dl`), uplink fifo, MMIO addresses/sizes for A/B buffers, toggle bits, and waitqueue/stat counters.
- `struct config_table` and `struct toggles` describe the on-card mailbox layout; there are separate big-endian/little-endian layouts.
- Interrupt tokens (`MDM_*`, `DIAG_*`, `APP*_*`, `CTRL_*`, `RESET`) and toggle handling drive all transport logic.

Dependencies and integration role:
- Integrates as a PCI driver plus a dynamic tty driver (`name = "noz"`). Probe allocates per-port tty devices; remove tears them down.
- Uses MMIO reads/writes (`readw/readl`, `writew/writel`) to card memory, kfifo for uplink buffering, tty flip buffers for downlink delivery, and sysfs attributes (`card_type`, `open_ttys`) for simple observability.
- `interrupt_handler()` is the protocol engine: reset/init handshake, flow-control exchange, receive path, transmit completion, and per-port flip pushing.

Risks and study notes:
- Toggle synchronization is fragile by design: `handle_data_dl()` / `handle_data_ul()` treat unexpected A/B ordering as “out of sync” and log errors.
- Flow control and tty throttling are tightly coupled; `receive_data()` disables downlink interrupts if the tty is throttled, and `ntty_unthrottle()` must re-enable them.
- Device teardown has an explicit race comment in `tty_exit()` and uses a polling loop on `open_ttys`, which is a weak shutdown strategy.
- Start with `nozomi_read_config_table()`, `nozomi_setup_memory()`, and `interrupt_handler()`; those explain the hardware/software contract better than the tty methods alone.
