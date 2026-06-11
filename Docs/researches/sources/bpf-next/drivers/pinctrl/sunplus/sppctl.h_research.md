# Research: sources/bpf-next/drivers/pinctrl/sunplus/sppctl.h

Source group: `group-003062-5d27416af0b3`
Grouped report: `Docs/researches/groups/group-003062-5d27416af0b3_research.md`

## `sources/bpf-next/drivers/pinctrl/sunplus/sppctl.h`
- Purpose: shared internal header for the SP7021 driver, defining register layout constants, helper macros, enums, shared structs, and extern table contracts.
- Important symbols: register offsets such as `SPPCTL_GPIO_OFF_*`; masked-write helpers `SPPCTL_SET_MOON_REG_BIT` and `SPPCTL_CLR_MOON_REG_BIT`; table-construction macros `FNCE`, `FNCN`, and `EGRP`; sentinel `SPPCTL_IOP_CONFIGS`.
- Data model: enums `mux_first_reg`, `mux_master_reg`, and `pinmux_type` encode the driver’s three-way pin classification logic; `struct sppctl_pdata` is the main per-device state; `struct sppctl_func` and `struct sppctl_grp` describe function/group tables supplied externally.
- Dependencies: pulls in GPIO, pinctrl, spinlock, and kernel type headers; declares extern arrays like `sppctl_list_funcs[]`, `sppctl_gpio_list_s[]`, and `sppctl_pins_all[]`, which are required from the SoC-specific companion object.
- Integration role: this header is the ABI between generic runtime code in `sppctl.c` and the SP7021-specific static data file.
- Risks: several hardware-description fields are stored as `u8`, so the layout assumes register offsets, bit widths, and group values remain within that range. `SPPCTL_IOP_CONFIGS` is a raw magic value in the same space as other packed pin-config bytes.
- Study notes: the comments document the MOON register mask/control convention that explains why many writes in `sppctl.c` synthesize both a mask bit and a data bit.
