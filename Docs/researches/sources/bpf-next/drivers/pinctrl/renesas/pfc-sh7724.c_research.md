# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7724.c

Source group: `group-003054-b238ad969014`
Grouped report: `Docs/researches/groups/group-003054-b238ad969014_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7724.c`
- **Purpose:** SH7724 pinmux description, explicitly derived from SH7723 but extended for a richer mux fabric and more multimedia/storage/networking functions.
- **Important symbols/configuration:** The selector namespace is more granular: single-bit states like `PSA15_0/1` through `PSE0_0/1` are combined in `PINMUX_DATA()` calls, so one function may depend on several selector bits plus the port’s `PTx_FN` state. Key tables remain `pinmux_data[]`, `pinmux_pins[]`, `pinmux_func_gpios[]`, `pinmux_config_regs[]`, `pinmux_data_regs[]`, and final `sh7724_pinmux_info`. `pinmux_config_regs[]` includes `PSELA`..`PSELE`.
- **Dependencies:** Depends on `cpu/sh7724.h` and `sh_pfc.h` macros/types; the file itself contains no procedural logic.
- **Integration role:** Encodes muxing for BSC, KEYSC, ATAPI, LCDC, SCIF0-5, dual VIO paths, FSI/AUD, RMII, MMC, SDHI0/1, MSIOF0/1, TSIF, IrDA, DMAC, and IRQ. It is effectively a hardware routing manifest for the SoC.
- **Risks:** Compared with SH7723, many routes require conjunctions of multiple selector bits, so misreading one `PS*` state can invalidate the whole path. Several pads serve three unrelated domains, which makes subsystem coexistence sensitive to platform pinctrl configuration. Hard-coded register addresses and reserved holes are also silicon-specific and therefore ABI-critical for low-level bring-up.
- **Study notes:** Compare this file directly with SH7723 to see the model shift from grouped selector labels to explicit bit-state labels. To decode any pad, read the `PINMUX_DATA()` entry first, then find the matching `PSELA`..`PSELE` bits and the corresponding `P?CR` port mode entry.
