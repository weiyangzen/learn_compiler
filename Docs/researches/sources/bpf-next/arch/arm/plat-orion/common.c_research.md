# Research: sources/bpf-next/arch/arm/plat-orion/common.c

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/common.c`
Purpose: central board-support helper library that instantiates common Orion platform devices and clock lookups.

Important symbols/configuration: `orion_clkdev_add/init`; reusable `fill_resources` and `fill_resources_irq`; per-device init entry points for UART0-3, RTC, GE00/01/10/11 ethernet, I2C, SPI, XOR0/1 DMA, EHCI0/1/2, SATA, and crypto.

Dependencies: Linux platform-device framework, serial8250 data structures, clk/clkdev, mv643xx ethernet/i2c, XOR DMA pdata, EHCI Orion pdata, SATA pdata, DMA masks, and the exported names/macros from those subsystems.

Integration role: machine-specific init code can call these helpers with MMIO bases/IRQs/clock handles instead of open-coding platform-device setup. The file effectively standardizes Orion peripheral registration.

Risks: uses many static singleton `platform_device`/resource objects, so helpers are one-shot initializers, not reusable constructors. Several resources use `end = start + size` or pass `size - 1` inconsistently via `fill_resources*`, so callers must know whether `size` means span or last offset. `uart_get_clk_rate()` enables clocks but never disables them, presumably intentionally for always-on UARTs.

Study notes: `ge_complete()` shows the shared-device pattern used by mv643xx Ethernet. Compare the four GE init functions to understand how SoC variants share IP blocks but differ in MDIO/IRQ wiring.
