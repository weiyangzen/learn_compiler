# Research: sources/bpf-next/arch/arc/plat-axs10x/axs10x.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-axs10x/axs10x.c`
Purpose: early board bring-up for AXS101 and AXS103, including interrupt wiring, FPGA/board version reporting, and for AXS101 extensive AXI aperture programming for CPU-card/mainboard memory views. Important symbols are `axs10x_enable_gpio_intc_wire`, `axs10x_print_board_ver`, `axs10x_early_init`, AXS101 aperture tables and `axs101_set_memmap`, `axs101_early_init`, `axs103_early_init`, and `MACHINE_START` blocks for `AXS101`/`AXS103`. Dependencies are raw MMIO register programming, DT blob patching for quad-core AXS103 clock rate, ARC machine-description registration, and platform-specific CREG layouts. Integration role: this is the early firmware-like setup layer that makes the board’s bus topology, IRQ routing, and UART/clock behavior usable before normal drivers probe. Risks/study notes: the file encodes board wiring and memory-decoder topology directly in constants, so it is extremely hardware-specific; the in-place DT patching for quad-core AXS103 is also a notable non-generic workaround.
