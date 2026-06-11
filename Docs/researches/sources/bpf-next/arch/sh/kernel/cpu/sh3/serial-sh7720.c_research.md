# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh7720.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/serial-sh7720.c`
- SH7720 serial pin configuration with separate paths for full RTS/CTS vs TX/RX-only mode. It toggles `PORT_PTCR` or `PORT_PVCR` based on `mapbase` for SCIF0/1.
- Depends on `cpu/gpio.h` port control register macros. Study note: this is a good example of serial driver/platform split, where the driver asks for pins and the SoC code encodes mux policy.
