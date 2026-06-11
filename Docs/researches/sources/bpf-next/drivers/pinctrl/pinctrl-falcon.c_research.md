# Research: sources/bpf-next/drivers/pinctrl/pinctrl-falcon.c

Source group: `group-003018-4fe8aea6aa0e`
Grouped report: `Docs/researches/groups/group-003018-4fe8aea6aa0e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-falcon.c`
- Purpose: Lantiq Falcon pinctrl driver built around a SoC-specific mux matrix (`falcon_mfp`), named groups/functions, and a custom LTQ pinconf interface for pull, slew rate, and drive current.
- Important symbols/config:
  - Register layout is encoded by `LTQ_PADC_*`; mux registers are per-pin (`LTQ_PADC_MUX(x)`), while pull/slew/drive are bitmaps.
  - `MFP_FALCON()` defines each pin’s four mux slots; `GRP_MUX()` builds named groups bound to one mux value.
  - `falcon_mfp`, `falcon_grps`, and `falcon_funcs` are the main static topology tables consumed by the generic Lantiq backend.
  - `falcon_cfg_params` maps DT properties `lantiq,pull`, `lantiq,drive-current`, and `lantiq,slew-rate` to LTQ pinconf params.
- Dependencies/integration:
  - Relies heavily on `pinctrl-lantiq.h` and `ltq_pinctrl_register()`; this file mostly supplies Falcon-specific tables and register callbacks.
  - `pinctrl_falcon_probe()` discovers pad controller bank nodes via `for_each_compatible_node(..., "lantiq,pad-falcon")`, maps each bank, loads per-bank pin descriptors, enables clocks, then registers one aggregated pinctrl device.
  - `falcon_mux_apply()` is the SoC-specific mux write hook used by the shared Lantiq pinmux layer.
- Risks:
  - `falcon_pinconf_set()` only writes `BIT(pin)` into the selected register; it does not clear opposite pull state or clear a bit to represent “0”. For pull config, any `arg != 1` becomes pull-up, so disable semantics are absent here.
  - Because `pad_w32()` writes the whole register, pinconf writes can overwrite other pins’ settings unless the hardware register is write-1-to-enable. The file does not use its own `pad_w32_mask()` helper here.
  - Group pinconf ops are stubbed out with `-ENOTSUPP`.
  - Probe uses raw `clk_get()`/`clk_enable()` without visible matching disable/unprepare in this file.
- Study notes:
  - The driver mixes two models: mux is per-pin register state, while config is per-bank bitmaps.
  - `lantiq_load_pin_desc()` dynamically names pins as `ioN`; `pad_count[bank]` tracks valid pin count per bank, while probe also maintains a separate total `pad_count`.
  - Function/group naming is not purely 1:1 with peripherals: e.g. SPI is split into `"spi"`, `"spi cs0"`, `"spi cs1"` groups under one `"spi"` function.
