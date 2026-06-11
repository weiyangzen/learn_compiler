# Research: sources/bpf-next/drivers/tty/serial/sb1250-duart.c

Source group: `group-003386-01eff32783bd`
Grouped report: `Docs/researches/groups/group-003386-01eff32783bd_research.md`

## `sources/bpf-next/drivers/tty/serial/sb1250-duart.c`
Purpose: Driver for Broadcom SiByte/BCM1xxx on-chip DUARTs. It manages dual-channel shared-register blocks, exposes up to four UART lines depending on SoC, supports console mode, and handles a documented hardware workaround requiring extra mode-register reads after accesses.

Important symbols/configuration:
- `struct sbd_duart` models shared control space; `struct sbd_port` models each channel with `uart_port`, shared-control mapping pointer, and TX/initialization state.
- Accessor split is central:
  - `read_sbdchn` / `write_sbdchn` for per-channel regs
  - `read_sbdshr` / `write_sbdshr` for shared regs
  - `__war_sbd1956()` applies the SB1 pass-2 glitch workaround after accesses.
- Main UART ops: `sbd_set_termios`, `sbd_startup/shutdown`, `sbd_receive_chars`, `sbd_transmit_chars`, `sbd_status_handle`.
- `sbd_probe_duarts()` statically enumerates ports from SoC type and populates global `sbd_duarts[]`.

Dependencies/integration:
- Relies on SiByte/BCM SoC headers for register addresses, IRQ numbering, and DUART bit definitions.
- Uses serial core but not platform or PCI buses; registration is purely module-init plus static hardware discovery.
- Console support (`duart`) maps MMIO lazily in setup and uses polling output.

Risks:
- Resource/mapping lifecycle is nontrivial because each channel has separate MMIO space plus a shared controller space protected by `refcount_t map_guard`.
- `sbd_set_termios()` preserves masked bits from current hardware state rather than rebuilding registers from scratch; this is deliberate but fragile.
- No explicit PM/runtime PM handling.
- Static SoC-type-based discovery limits flexibility and assumes fixed address maps.

Study notes:
- This file is a good example of a serial driver for non-enumerable SoC hardware with split shared/per-channel MMIO.
- The bug-1956 workaround is operationally important; any future refactor of register access must preserve it.
