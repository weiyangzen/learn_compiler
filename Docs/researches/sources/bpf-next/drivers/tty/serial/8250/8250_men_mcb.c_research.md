# Research: sources/bpf-next/drivers/tty/serial/8250/8250_men_mcb.c

Source group: `group-003377-b8882d8c8a37`
Grouped report: `Docs/researches/groups/group-003377-b8882d8c8a37_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_men_mcb.c`
- Purpose/integration: MEN MCB-bus UART driver for Z025/Z057/Z125 IP cores, discovering how many UARTs exist and registering one 8250 port per instance.
- Important symbols/deps: `read_uarts_available_from_register()` inspects a global capability register at `+0x40`; `read_serial_data()` maps bit positions to fixed per-UART offsets; `men_lookup_uartclk()` derives a board-dependent base clock from `mdev->bus->name`. Probe loops over discovered ports, sets `UPF_IOREMAP|UPF_BOOT_AUTOCONF`, and registers each against the shared IRQ from `mcb_get_irq()`.
- Risks/study notes: board-name string matching is a heuristic and directly changes baud behavior. The register-based UART-discovery path returns `-EINVAL` on any unexpected bit pattern, so partially populated or revised encodings would fail hard.
