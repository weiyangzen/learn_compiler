# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7264.c

Source group: `group-003052-c1ddf23d3c3f`
Grouped report: `Docs/researches/groups/group-003052-c1ddf23d3c3f_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7264.c`
Purpose: Pinmux description for `SH7264`, covering GPIO-capable pins across ports A-K plus alternate-function selection for interrupt lines, storage, bus, timer, serial, multimedia, and display interfaces.

Important symbols/configuration:
- The big `enum` separates logical IDs into data/input/output/function/mark ranges, similar to other legacy SH `sh_pfc` drivers.
- Mode selectors such as `PB22MD_*`, `PE1MD_*`, `PF12MD_*`, `PG20MD_*`, `PJ2MD_*`, and `PK11MD_*` encode alternate-function bit patterns for each pin.
- `pinmux_data[]` binds each pin/function mark to the required mode field and, where relevant, to direction state.
- `pinmux_pins[]` enumerates GPIO-backed pins; comments note special cases like Port H lacking a normal data register and Port I not existing on the device.
- `pinmux_func_gpios[]` exposes a wide alternate-function surface: IRQ/PINT, CAN, DMAC, BSC, TMU, SCIF, RSPI, IIC3, SSI/SIOF/SPDIF, NANDFMC, SDHI, and VDC3/LCD signals.
- `pinmux_config_regs[]` defines all mode and I/O-direction registers with raw MMIO addresses (`PBCR*`, `PCCR*`, `PDCR*`, `PECR*`, `PFCR*`, `PGCR*`, `PHCR*`, `PJCR*`, `PKCR*`, `*IOR*`).
- `pinmux_data_regs[]` describes the GPIO data registers for ports that have them.
- `sh7264_pinmux_info` publishes the descriptor to the generic framework.

Dependencies:
- Includes `linux/kernel.h`, `<cpu/sh7264.h>`, and `sh_pfc.h`.
- Uses the same generic macro layer as other SH pinmux files.

Integration role:
- Acts as the SoC-specific backend data for the `sh_pfc` driver. Board code or DT pin configuration ultimately selects among these marks to route SH7264 pins to peripherals.

Risks:
- The file is another large hand-maintained mux matrix; accidental copy/paste errors are plausible and hard to validate from the compiler alone.
- Function overlap is especially high on ports F/G/J/K, where storage, LCD/VDC, serial, timer, and SPI functions compete for the same pins.
- Some ports are irregular: Port H uses port-register-backed data semantics, and Port I is absent. Those exceptions increase the chance of mistaken assumptions in generic tooling or future edits.
- A few entries visibly reference nearby symbols in ways that deserve manual verification when changed, especially around grouped SD/LCD/PINT mappings.

Study notes:
- Compared with `pfc-sh7203.c`, this file has a broader peripheral mix and more 3-bit mode fields, especially on ports F/G/J.
- Good entry points are Port G and Port F: they show the richest multiplexing and most of the multimedia/display interactions.
- For ABI-sensitive work, the critical artifacts are the register addresses and exact mode-field value ordering, not the comments alone.
