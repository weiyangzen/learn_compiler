# Research: sources/bpf-next/drivers/tty/serial/pmac_zilog.c

Source group: `group-003385-7634b4d635dd`
Grouped report: `Docs/researches/groups/group-003385-7634b4d635dd_research.md`

## `sources/bpf-next/drivers/tty/serial/pmac_zilog.c`
- Purpose: serial driver for PowerMac/Mac Z85c30 ESCC channels, handling normal serial, internal modem, and IrDA variants, with separate probe paths for `CONFIG_PPC_PMAC` macio/OF systems and non-OF platform-device systems.
- Register model: the driver keeps full shadow copies in `uap->curregs[]`; `pmz_load_zsregs()` performs ordered ESCC reprogramming, while `pmz_maybe_update_regs()` defers writes if TX is active to avoid disrupting an in-flight character.
- Interrupt/data path: a shared interrupt on channel A reads `R3` pending bits and services both channel A and B; RX is handled by `pmz_receive_chars()`, status changes by `pmz_status_handle()`, and TX progression by `pmz_transmit_chars()`.
- Configuration flow: `pmz_convert_to_zs()` translates termios to Zilog register fields, status masks, parity mask, and baud generator settings; `__pmz_set_termios()` adds IrDA-specific codec setup through `pmz_irda_setup()` or modem-status enablement for normal ports.
- Hardware bring-up: `__pmz_startup()` powers the SCC via `pmz_set_scc_power()`, runs the `pmz_fix_zero_bug_scc()` workaround, resets the channel, seeds sane defaults, enables RX/TX, and snapshots modem status; normal `pmz_startup()` then requests IRQs, optionally delays for modem power, and enables channel interrupts.
- Integration role: early `pmz_probe()` walks OF `escc` nodes (or platform devices on non-PPC) to prebuild `pmz_ports[]` before `uart_register_driver()`, enabling console setup before full device-driver attachment; later `pmz_attach()` binds those prepared ports to macio/platform devices and registers them with serial core.
- Risks/study notes: this driver is extremely stateful and timing-sensitive, especially around deferred register loads, power sequencing, and IrDA mode switching; console and normal paths share hardware with minimal abstraction, so cached register consistency is critical; the visible code explicitly notes missing DMA and delayed-shutdown TODOs.
