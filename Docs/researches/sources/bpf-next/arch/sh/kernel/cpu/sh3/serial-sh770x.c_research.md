# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh770x.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh770x.c`
- Platform serial pin setup helper for SH770x SCIF/IRDA ports. `sh770x_sci_init_pins()` reprograms `SCPCR/SCPDR` to select pin function and optionally force RTS when hardware flow control is disabled.
- Exported integration surface is `struct plat_sci_port_ops sh770x_sci_port_ops`, referenced by setup files. Study note: comments reveal inverted semantics around RTS/CTS setup; read code rather than trust prose.
