## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7269.c`
Purpose: static SoC pinmux description for SH7269. It enumerates GPIO/data/input/output/function states, names all alternate-function “marks”, maps them into `pinmux_data[]`, declares GPIO-capable pins in `pinmux_pins[]`, exposes function GPIOs in `pinmux_func_gpios[]`, and binds everything to hardware register layouts in `pinmux_config_regs[]`/`pinmux_data_regs[]` for `sh7269_pinmux_info`.

Important symbols/configuration: the large `enum` is the ABI for every later table; `PINMUX_DATA(...)` entries connect logical marks to mode selectors like `PB22MD_*`; `PINMUX_CFG_REG[_VAR]` encodes register addresses, bit widths, and selector ordering; `PINMUX_DATA_REG` maps data-register bits to per-pin data IDs. Port H is explicitly special-cased as lacking a normal data register, and Port I is absent from the device.

Dependencies/integration: depends almost entirely on `sh_pfc.h` macros/types and `cpu/sh7269.h`. Integration is old-style Renesas PFC wiring through `const struct sh_pfc_soc_info sh7269_pinmux_info`, with no higher-level pin groups/functions array; consumers appear to use direct function GPIO IDs plus config/data register descriptions.

Risks: this file is table-heavy and correctness is fragile. Visible hazards include the explicit TODOs about `PG17`/`PG16` mode-field width ambiguity, duplicated mode aliases on shared clocks/signals, and at least one suspicious selector mismatch: `PG20` maps `LCD_DATA20_PG20_MARK` using `PG21MD_010` instead of `PG20MD_010`. Port H also has `PHx_DATA` enums but no matching `PINMUX_DATA_REG`, so handling relies on external core assumptions.

Study notes: read it in layers: enum IDs first, then `pinmux_data[]` for mux meaning, then `pinmux_config_regs[]` for actual register encoding. The BSC/LCD/video/audio/can blocks are multiplexed across the same ports, so conflicts are best understood from contiguous port sections rather than by peripheral name.

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh73a0.c`
Purpose: full pinctrl/PFC description for SH73A0/R-Mobile, covering GPIO port metadata, mux selectors, named peripheral groups/functions, IRQ routing, bias handling, and a small embedded regulator used to switch SDHI/MMC VQMMC behavior.

Important symbols/configuration: `PORT_ALL(...)`/`CPU_ALL_PORT(...)` macros generate the dense port enum space (`PORT0`..`PORT309`); `pinmux_data[]` maps function marks to `PORTx_FNn` states and optional `MSEL2CR/MSEL3CR/MSEL4CR` selector bits; `SH73A0_PIN_*` macros define per-pin direction and pull capabilities in `pinmux_pins[]`; `pinmux_groups[]` and `pinmux_functions[]` are the newer pinctrl-facing grouping model; `pinmux_config_regs[]` lists every `PORTCR` register plus mux-selector control registers; `pinmux_irqs[]` binds GPIO-capable interrupt sources.

Dependencies/integration: heavily depends on `sh_pfc.h` metaprogramming/macros and on Linux regulator/pinctrl infrastructure (`regulator_desc`, `regulator_ops`, `rmobile_pinmux_get_bias`, `rmobile_pinmux_set_bias`). Integration is through `sh73a0_pinmux_info`, whose `.ops` adds SoC-specific init, bias access, and `pin_to_portcr` translation. `sh73a0_pinmux_soc_init()` registers `vccq_mc0` as a regulator supplying `vqmmc` for SDHI instances.

Risks: the file encodes many alternate locations for the same peripheral, often guarded by `MSEL*` bits, so invalid combinations are easy to create if tables drift. The regulator code assumes `pfc->windows[1].virt + 4` is the correct MSEL register window and uses raw bit 28, so window ordering is an implicit contract. Group/function naming is broad but duplicated-function variants (`scifa5`, `scifb`, `msiof2`, `lcd2`, multiple `i2c2/i2c3` routes) make conflict analysis nontrivial. Because most definitions are macro-generated, debugging usually requires expanding macro intent mentally rather than reading literal declarations.

Study notes: this file is best understood in four passes: `enum`/marks, `pinmux_data[]` mux rules, `pinmux_groups[]`/`pinmux_functions[]` peripheral composition, then `pinmux_config_regs[]`/`pinmux_data_regs[]`/`pinmux_irqs[]` hardware binding. The embedded regulator and bias ops are the few imperative parts and are the main places with runtime behavior instead of static data.

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7720.c`
Purpose: static SH7720 pinmux table describing port-level GPIO modes, alternate-function selections, selector bits (`PSELA`..`PSELD`), config-register layouts, and data-register bit mappings for the SH PFC core.

Important symbols/configuration: the `enum` defines GPIO data/input/output/function states per port (`PTA`..`PTV`), selector states for `PSELA/B/C/D`, and named peripheral marks. `pinmux_data[]` ties each mark to a port function state, sometimes additionally requiring selector values like `PSELB_15_14_11`. `pinmux_pins[]` declares GPIO-capable pins, `pinmux_func_gpios[]` exposes all alternate functions, `pinmux_config_regs[]` maps per-port control registers such as `PACR`/`PBCR`, and `pinmux_data_regs[]` maps read/write data registers like `PADR`, `PBDR`, etc.

Dependencies/integration: depends on `sh_pfc.h` and `cpu/sh7720.h`; integration is the older `sh_pfc_soc_info` style via `sh7720_pinmux_info` with function GPIOs rather than pin groups. The file binds many subsystems visible in the marks: BSC, LCDC, AFE, IIC, DAC/ADC, USB, INTC, PCC, HUDI/JTAG, DMAC, SIOF, SCIF, TPU, SIM, MMC, and system-status outputs.

Risks: selector coupling is dense and easy to misread because the same pin can switch between unrelated peripherals through shared `PSELA`/`PSELB`/`PSELC`/`PSELD` bits. Some ports support only input or limited output modes (`PTE6`, `PTF*`, etc.), so assumptions based on neighboring ports will be wrong. There is also an apparent register-address anomaly in `pinmux_data_regs[]`: `PDDR` is listed at `0xa4050126` while nearby data registers are in the `0xa405014x` range, which is worth verifying against the hardware manual rather than assuming it is a typo.

Study notes: unlike SH73A0, this file is compact and port-centric. Start with per-port sections in `pinmux_data[]`, then cross-check selector-controlled alternates with the `PSEL*` enum values and `PINMUX_CFG_REG` entries. Peripheral meaning is easier to recover from `pinmux_func_gpios[]` than from the raw enum alone.
