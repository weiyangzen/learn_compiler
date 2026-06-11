# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv1812h.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv1812h.c`
- Purpose: generated SoC-specific pin database and voltage-dependent electrical-characteristic tables for the CV1812H pinctrl driver.
- Important symbols: `enum CV1812H_POWER_DOMAIN`, `cv1812h_power_domain_desc`, `cv1812h_vddio_cfg_ops`, `cv1812h_pins`, `cv1812h_pin_data`, `cv1812h_pindata`, `cv1812h_pinctrl_ids`.
- Dependencies: relies on shared CV18xx core from `pinctrl-cv18xx.h`/`cv1800_*_ops`, generic probe `sophgo_pinctrl_probe`, and DT pin IDs from `dt-bindings/pinctrl/pinctrl-cv1812h.h`.
- Integration role: binds `"sophgo,cv1812h-pinctrl"` to the common Sophgo framework; the big `cv1812h_pin_data` table maps each pin to power domain, IO type, mux/conf register area, and offsets.
- Electrical behavior: `get_pull_up/down`, `get_oc_map`, and `get_schmitt_map` vary by `cv1800_pin_io_type` and by `power-source` state for dual-voltage pads.
- Risks: power-state-dependent helpers return `-EINVAL` if `psmap[domain]` is unset or inconsistent; table correctness is critical because all register offsets and mux limits are data-driven.
- Study notes: `CV1800_FUNC_PIN` entries omit pinconf registers for non-configurable/audio/ETH pads; `CV1800_GENERATE_PIN_MUX2` marks pads needing secondary mux programming.
