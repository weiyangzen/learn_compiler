# Research: sources/bpf-next/arch/mips/include/asm/mach-rc32434/gpio.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/gpio.h`
Purpose: GPIO register layout and alternate-function definitions for the RB532/RC32434 platform. Key items are `struct rb532_gpio_reg`, bit definitions for UART/M&P/PCI/NAND-related pins, board-level GPIO numbers, and extern setters for interrupt level/status/function; dependencies are core integer types and external implementations of the `rb532_gpio_*` functions. Integration role is pinmux/GPIO control and board-specific interrupt handling; risk is mixed abstraction levels where raw SoC bits and board semantic names share one namespace.
