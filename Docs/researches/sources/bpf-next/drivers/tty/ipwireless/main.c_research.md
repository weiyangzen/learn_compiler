# Research: sources/bpf-next/drivers/tty/ipwireless/main.c

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/main.c`
- Purpose: PCMCIA-facing entrypoint for the IPWireless 3G driver. It matches supported cards, claims I/O and memory windows, creates the hardware/network/TTY sublayers, and tears everything down on removal.
- Important symbols/configuration: `ipw_ids` is the PCMCIA ID table; module params `ipwireless_debug`, `ipwireless_loopback`, and `ipwireless_out_queue` control verbosity, raw RAS exposure, and PPP TX queue depth. `signalled_reboot_work()` and `signalled_reboot_callback()` convert a hardware reboot signal into process-context `pcmcia_reset_card()`.
- Dependencies: heavy PCMCIA API use (`pcmcia_request_io`, `pcmcia_request_window`, `pcmcia_map_mem_page`, `pcmcia_request_irq`, `pcmcia_enable_device`), MMIO mapping via `ioremap`, and internal subsystems from `hardware.h`, `network.h`, and `tty.h`.
- Integration role: `config_ipwireless()` is the orchestration point. It probes resources, initializes hardware v1 state, installs the interrupt handler, creates `ipwireless_network` and `ipwireless_tty`, then runs `ipwireless_init_hardware_v2_v3()` before enabling the device so interrupts only arrive after software is ready.
- Risks: cleanup paths are manual and multi-stage; error unwinding is easy to break. `config_ipwireless()` returns `-1` on failure instead of propagating specific error codes. Lifetime depends on `ipwireless_detach()` always tolerating partial initialization.
- Study notes: follow resource ownership across `ipwireless_probe()`, `config_ipwireless()`, `release_ipwireless()`, and `ipwireless_detach()`; this file is the top-level lifecycle map for the driver.
