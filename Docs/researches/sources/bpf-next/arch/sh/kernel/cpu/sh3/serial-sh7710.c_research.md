# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh7710.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh7710.c`
- Tiny port-mux helper for SH7710. It checks `uart_port.mapbase` and clears bits in `PACR/PBCR` to enable the correct serial pins.
- Integration is again through `plat_sci_port_ops`. Main risk is that address-based port identity is brittle but standard for these platform files.
