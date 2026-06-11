# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042-ops.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042-ops.c`
- Purpose: shared operational logic for SG2042-style pinctrl blocks with packed halfword registers.
- Important symbols: `struct sg2042_priv`, `sg2042_get_pin_reg`, `sg2042_set_pin_reg`, exported `sg2042_pctrl_ops`, `sg2042_pmx_ops`, `sg2042_pconf_ops`, `sg2042_cfg_ops`.
- Dependencies: uses `struct sg2042_pin` and pin flags from `pinctrl-sg2042.h`, plus the Sophgo common mux/pinconf wrappers.
- Integration role: abstracts the SG2042 register format where two pins can share one 32-bit register and one pin may live in the high 16 bits (`PIN_FLAG_WRITE_HIGH`).
- Pinconf behavior: supports bias disable/up/down, drive strength in microamps, and Schmitt enable; drive strength also controls `PIN_IO_OUTPUT_ENABLE` unless `PIN_FLAG_NO_OEX_EN` is set.
- Special flags: `PIN_FLAG_ONLY_ONE_PULL` switches between two-bit “single pull direction” encoding and separate up/down bits; `PIN_FLAG_NO_PINMUX` disables mux writes for strap/test pins.
- Risks: `PIN_CONFIG_INPUT_SCHMITT_ENABLE` only sets the bit and there is no visible way to clear it through pinconf; `compute_pinconf_config()` returns raw errors, but upper common layers may collapse them.
- Study notes: `sg2042_dt_get_pin_mux()` uses the upper 16 bits of DT `pinmux`; unlike CV18xx there is no group power-source enforcement here.
