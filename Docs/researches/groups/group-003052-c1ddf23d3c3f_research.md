## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a779h0.c`
Purpose: SoC-specific pin controller description for Renesas R-Car `r8a779h0`, supplying the `sh_pfc` core with pin identities, mux choices, register layouts, drive strength, bias, and I/O-voltage control metadata.

Important symbols/configuration:
- `CFG_FLAGS` enables drive-strength and pull-up/down support by default; some GPIO banks also add `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33`.
- `CPU_ALL_GP` / `CPU_ALL_NOGP` define the full pin inventory, including three non-GPIO voltage-selector pins `VDDQ_AVB[0-2]`.
- `GPSR*`, `IP*SR*`, `MOD_SEL4_*`, `PINMUX_GPSR`, `PINMUX_IPSR`, and `PINMUX_MOD_SELS` encode the mux matrix and selection bitfields.
- `pinmux_data[]` is the authoritative function-to-register-value mapping, including plain GPSR selections and `PINMUX_IPSR_MSEL(...)` cases for I2C alternate select bits.
- Large families of `*_pins[]` / `*_mux[]` arrays define reusable groups for AVB, CAN-FD, HSCIF/SCIF, I2C, MMC, MSIOF, QSPI, PWM, SSI, TPU, etc.
- `pinmux_config_regs[]`, `pinmux_drive_regs[]`, `pinmux_bias_regs[]`, and `pinmux_ioctrl_regs[]` hardcode MMIO register addresses and per-bit layouts.
- `r8a779h0_pin_to_pocctrl()` maps a pin to the relevant POC register for voltage control; `r8a779h0_pinmux_info` exports the whole table set.

Dependencies:
- Includes Linux core headers plus local `sh_pfc.h`.
- Uses framework macros/helpers such as `RCAR_GP_PIN`, `PINMUX_CFG_REG*`, `SH_PFC_PIN_GROUP`, `SH_PFC_FUNCTION`, `rcar_pinmux_get_bias`, and `rcar_pinmux_set_bias`.

Integration role:
- This is pure data/model code for the Renesas pinctrl driver. The generic `sh_pfc` core consumes `r8a779h0_pinmux_info` to program GPSR/IPSR/MOD_SEL/drive/bias/POC registers at runtime from device-tree pinctrl states.

Risks:
- The file is heavily table-driven and mostly macro-expanded; small copy/paste mistakes can silently misroute pins or register bits.
- Many pins participate in overlapping groups (`SCIF` vs `HSCIF`, `AVB` MII vs RGMII, IRQ vs peripheral), so board DTS choices must avoid illegal combinations.
- `r8a779h0_pin_to_pocctrl()` only covers selected GPIO ranges and the three VDDQ pins; unsupported pins return `-EINVAL`, so not every pin has voltage-switch support.
- Visible comment drift exists in a few spots, which is a maintenance hazard in such a dense mapping file.

Study notes:
- Read it in layers: pin inventory/macros, mux enums/marks, `pinmux_data[]`, group arrays, then register tables.
- The key ABI-relevant content is the register address map and bitfield ordering; that is what must stay synchronized with hardware manuals.
- AVB0/1/2 are the richest examples because they exercise mux groups, drive control, bias control, and POC voltage selection together.

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7203.c`
Purpose: Pinmux definition for the older `SH7203` CPU, modeling GPIO data pins, input/output direction control, alternate-function modes, and the register layout needed by the legacy `sh_pfc` core.

Important symbols/configuration:
- The main `enum` partitions IDs into `PINMUX_DATA_*`, `PINMUX_INPUT_*`, `PINMUX_OUTPUT_*`, `PINMUX_FUNCTION_*`, and `PINMUX_MARK_*`.
- Port mode selectors such as `PB12MD_*`, `PD7MD_*`, `PE1MD_*`, `PF7MD_*` represent the encoded alternate-function values written into control registers.
- `pinmux_data[]` ties each logical mark to the required mode bits and direction constraints, e.g. `FORCE_IN`/`FORCE_OUT` for mux options that cannot behave as generic bidirectional GPIO.
- `pinmux_pins[]` lists physical GPIO-capable pins across ports A-F; `pinmux_func_gpios[]` enumerates exported function GPIO names.
- `pinmux_config_regs[]` models the mode/direction registers (`PBCR*`, `PCCR*`, `PDCR*`, `PECR*`, `PFCR*`, `*IOR*`, `IFCR`) with exact addresses and bit encodings.
- `pinmux_data_regs[]` maps the live data registers (`PADRL`, `PBDRL`, etc.) used for GPIO reads/writes.
- `sh7203_pinmux_info` is the exported SoC descriptor.

Dependencies:
- Includes `linux/kernel.h`, CPU-specific definitions from `<cpu/sh7203.h>`, and `sh_pfc.h`.
- Relies on generic `sh_pfc` macros like `PINMUX_DATA`, `PINMUX_CFG_REG*`, `PINMUX_DATA_REG`, `PINMUX_GPIO`, and `GPIO_FN`.

Integration role:
- Supplies the legacy SuperH pinctrl backend with all SH7203-specific mux and GPIO metadata. Consumers are generic GPIO/pinctrl code plus board support selecting functions such as BSC, TMU, SCIF, SSI, FLCTL, and LCDC.

Risks:
- Very dense manual tables make mode-bit transcription errors easy; one wrong `PBxMD_*` pairing can misconfigure hardware without compile-time detection.
- Several functions share the same pads with incompatible direction requirements; `FORCE_IN`/`FORCE_OUT` entries are critical and easy to overlook when extending the table.
- The file contains at least one visible suspicious mapping/comment pattern in the PB I2C/PINT/IRQ area, so cross-checking against the hardware manual matters before reusing or editing.

Study notes:
- This older style is flatter than the R-Car files: no named pin groups/functions, just raw data/mode tables plus function-GPIO exports.
- The fastest way to understand it is to follow one port end-to-end: enum IDs, `pinmux_data[]` bindings, `pinmux_pins[]`, then the corresponding `*CR*` and `*DR*` register definitions.
- BSC and PF multiplexing are good examples of how one pin can switch between bus, serial, LCD, and timer functions via small mode fields.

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
