# Research: sources/bpf-next/arch/mips/alchemy/devboards/platform.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/devboards/platform.c`
Purpose: shared devboard utilities for console output, power/reset hooks, RTC registration, PCMCIA socket registration, and NOR flash partitioning.

Important symbols/configuration: `prom_putchar()` chooses UART2 on Au1300 and UART0 otherwise; `db1x_late_setup()` installs `pm_power_off`, `_machine_halt`, `_machine_restart`, and registers `rtc-au1xxx`; `db1x_register_pcmcia_socket()` dynamically allocates platform resources for `db1xxx_pcmcia`; `db1x_register_norflash()` creates a `physmap-flash` device with a fixed YAMON-oriented partition scheme and swapboot-aware ordering.

Dependencies: BCSR helpers for power/reset, MTD physmap types, platform bus, PROM/CPU helpers.

Integration role: common support consumed by all devboard files rather than by the Alchemy SoC core.

Risks: `db1x_register_norflash()` always sets `nr_parts = 5` even though it conditionally fills a sixth “User FS” partition when swapped, which looks inconsistent and worth auditing; partition sizes assume a fixed flash top at `0x20000000` and YAMON layout.

Study notes: the NOR flash helper is the most ABI-relevant part because it defines visible MTD partition names/order.
