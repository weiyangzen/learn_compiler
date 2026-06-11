# Research: sources/bpf-next/arch/xtensa/platforms/xt2000/setup.c

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/xt2000/setup.c`
- Purpose: XT2000 board bring-up, device registration, restart/poweroff handling, and LED heartbeat.
- Important symbols/config: `led_print()`, `xt2000_power_off()`, `xt2000_restart()`, timer-based `xt2000_heartbeat()`, `_SERIAL_PORT` macro, `xt2000_serial8250_device`, `xt2000_sonic_device`, and `xt2000_setup_devinit()` via `device_initcall`.
- Dependencies: platform headers for LED/UART/SONIC addresses, Linux platform bus, serial8250 core, timers, sys-off API, and `cpu_reset()`.
- Integration role: registers two 8250 UARTs and one `xtsonic` platform device; initializes visible board status through LEDs and installs platform restart/power-off hooks.
- Risks/study notes: device registration return values are ignored; LED writes assume MMIO side effects through raw stores; heartbeat uses a global timer with no teardown path visible here because the board setup is effectively permanent.
