# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv18xx.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv18xx.c`
- Purpose: shared CV18xx pinctrl/pinmux/pinconf implementation for CV1812H/SG2000/SG2002-style SoCs.
- Important symbols: `struct cv1800_priv`, `cv1800_cfg_ops`, exported `cv1800_pctrl_ops`, `cv1800_pmx_ops`, `cv1800_pconf_ops`, plus helpers for DT mux decoding and power-source tracking.
- Dependencies: uses the Sophgo common layer (`sophgo_pctrl_dt_node_to_map`, `sophgo_pmx_set_mux`, `sophgo_pconf_set/group_set`) and SoC pin metadata from `struct cv1800_pin`.
- Integration role: owns SoC-generic logic such as validating per-pin mux encodings, enforcing homogeneous groups, mapping pinconf fields to registers, and ioremapping named `"sys"` and `"rtc"` resources.
- Key behavior: `cv1800_dt_node_to_map_post()` requires `power-source` on each group and pins it to the group’s power domain; `cv1800_set_power_cfg()` rejects conflicting voltage assignments across groups sharing one domain.
- Pinconf model: supports pull up/down, drive strength in microamps, Schmitt threshold in microvolts, power source, slew rate, and bus hold, but explicitly rejects `IO_TYPE_ETH` and `IO_TYPE_AUDIO`.
- Risks: `compute_pinconf_config()` silently ignores `PIN_CONFIG_POWER_SOURCE` because power is fixed elsewhere; callers only get `-ENOTSUPP` from `sophgo_pconf_set()` if computation fails, so more specific errors may be lost at upper layers.
- Study notes: dual-mux pads require main mux to equal `mux2.pfunc` before a secondary mux value is accepted; debug output prints live register contents and BGA-position formatting.
