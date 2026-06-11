# Research: sources/bpf-next/include/linux/misc/keba.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/misc/keba.h`
Purpose: definitions for KEBA auxiliary devices representing on-board controllers/peripherals.

Important symbols/configuration:
- One struct per child type: `keba_i2c_auxdev`, `keba_spi_auxdev`, `keba_fan_auxdev`, `keba_batt_auxdev`, `keba_uart_auxdev`.
- Each embeds `struct auxiliary_device` plus the resources needed by the child: MMIO `struct resource`, optional probe tables (`i2c_board_info`/`spi_board_info`), and UART IRQ.

Dependencies: auxiliary bus, resource handling, and forward-declared board-info structs from I2C/SPI subsystems.

Integration role: likely used by a KEBA parent driver to instantiate typed auxiliary children without repeating boilerplate resource containers.

Risks:
- Probe-table pointers are mutable, not `const`; ownership and lifetime need to be managed carefully by the parent.
- This is a shared layout between parent and child drivers, so field changes ripple across multiple modules.

Study notes: good example of auxiliary-bus composition using thin per-function carrier structs.
