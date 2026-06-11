# Research: sources/bpf-next/drivers/tty/serial/zs.c

Source group: `group-003390-e65b13446af5`
Grouped report: `Docs/researches/groups/group-003390-e65b13446af5_research.md`

## `sources/bpf-next/drivers/tty/serial/zs.c`
- Purpose: DECstation Zilog Z85C30 SCC serial driver for IOASIC-based systems, exposing up to four `ttyS*` ports across two SCC chips and handling unusual modem-line wiring between channel A and B.
- Core structures come from `zs.h`: `struct zs_port` stores cached SCC write registers, modem state, break state, and `clk_mode`; `struct zs_scc` groups two channels with a shared lock and IRQ reference count.
- Hardware access is register-indirect and timing-sensitive: `read_zsreg()`/`write_zsreg()` select indexed SCC registers via the control port, use `fast_iob()`, and enforce `udelay(2)` recovery gaps. `load_zsregs()` writes the cached programming sequence in hardware-safe order after draining output.
- RX/TX/IRQ flow: `zs_interrupt()` reads RR3 from channel A and prioritizes RX before status before TX for both channels; `zs_receive_chars()` interprets SCC error bits plus software-added break/sysrq flags; `zs_raw_transmit_chars()` sends one char at a time because FIFO depth is effectively 1.
- Modem-control handling is hardware-specific: for channel B, CTS/DCD come from B-side RR0, but RI/DSR are inferred from channel A signals because of board wiring. Helpers `zs_raw_get_ab_mctrl()` and `zs_raw_xor_mctrl()` centralize this mapping.
- Startup/shutdown share the chip IRQ via `atomic_t irq_guard`; the first opened channel requests the shared IRQ, the last closed channel frees it. `zs_reset()` performs SCC hardware reset once per chip, then reloads channel register images.
- Termios programming mutates cached write-register images (`regs[]`) for character size, parity, stop bits, BRG values, break/CTS/DCD interrupt enables, and RX enable, then pushes them with `load_zsregs()`.
- Integration role: no platform bus here; `zs_probe_sccs()` discovers up to two SCCs from DECstation interrupt/resource globals, initializes per-port metadata, then module init registers a fixed `uart_driver` and adds all discovered ports.
- Risks: much behavior depends on cached register state staying authoritative; direct hardware changes elsewhere would desynchronize the driver. Several helpers busy-wait with fixed loop counts (`*_drain`), so hung hardware degrades into polling timeouts rather than robust recovery. The modem-line remapping makes channel-B behavior non-obvious and easy to break.
- Study notes: console support is designed to coexist with PROM console use, so `zs_pm()` and console write paths intentionally manipulate TX enable/interrupts conservatively.
