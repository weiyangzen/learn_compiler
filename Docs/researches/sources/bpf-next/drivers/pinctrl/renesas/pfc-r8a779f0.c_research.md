# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a779f0.c

Source group: `group-003051-9fc81edb9e80`
Grouped report: `Docs/researches/groups/group-003051-9fc81edb9e80_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a779f0.c`

Purpose: SoC-specific Renesas PFC description for `r8a779f0`, wiring Linux pinctrl/sh-pfc core metadata to concrete pins, mux options, drive-strength, bias, and I/O-voltage control registers.

Important symbols/configuration:
- `CFG_FLAGS`, `CPU_ALL_GP`, `CPU_ALL_NOGP` define per-pin capabilities; most GPIO banks support drive strength and pull up/down, with selective `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33`.
- Large `GPSR*`, `IP*SR*`, `MOD_SEL1_*` macro tables encode mux bitfield values for GPIO/function select registers and I2C-related module selects.
- `pinmux_data[]` is the core mux database; notable special case is GP1[0:11], where some pins require `SEL_I2C*_0` / `SEL_I2C*_3` mode coordination instead of plain GPIO selection.
- `pinmux_groups[]` / `pinmux_functions[]` expose grouped peripherals: HSCIF/SCIF, I2C0-5, MMC, MSIOF0-3, PCIe CLKREQ, QSPI0/1, interrupts, and TSN0-2.
- `pinmux_config_regs[]`, `pinmux_drive_regs[]`, `pinmux_bias_regs[]`, `pinmux_ioctrl_regs[]` map logical mux/pad settings onto MMIO addresses; `unlock_reg = 0x1ff` matches PMMR-style masked writes.

Dependencies:
- Heavy reliance on `sh_pfc.h` macros/types such as `PINMUX_CFG_REG*`, `SH_PFC_PIN_GROUP`, `RCAR_GP_PIN`, `PINMUX_IPSR_*`, and shared helpers `rcar_pinmux_get_bias` / `rcar_pinmux_set_bias`.
- Uses Linux kernel integer/error infrastructure only lightly (`u16`, `u32`, `-EINVAL`).

Integration role:
- Exports `const struct sh_pfc_soc_info r8a779f0_pinmux_info`, which is the only visible integration object expected by the common Renesas pinctrl driver.
- `r8a779f0_pin_to_pocctrl()` connects pins from GP banks 0/1/3 to POC control registers, enabling voltage-domain control for eligible pads.

Risks:
- The mux model is highly table-driven; any bit-position or pin-number mistake silently misroutes peripherals.
- GP1 pins double as I2C pins via `MOD_SEL1`; consumers must coordinate mode-select state or GPIO usage can conflict with I2C exposure.
- `r8a779f0_pin_to_pocctrl()` rejects bank 2 pins for POC control; that appears intentional from visible tables, but callers must tolerate `-EINVAL`.
- Drive/bias tables cover only listed pads; missing entries mean pad features are unavailable even if the silicon might support them.

Study notes:
- TSN signals exist in paired “A” and “B” mux domains; the file models both via separate groups rather than one abstract Ethernet block.
- MMC/QSPI use `BUS_DATA_PIN_GROUP(...)` helpers to synthesize width-specific group names like `mmc_data4` and `qspi0_data2`.
- The overall pattern is: enum IDs -> `pinmux_data[]` relationships -> pin groups/functions -> register descriptions -> exported `sh_pfc_soc_info`.
