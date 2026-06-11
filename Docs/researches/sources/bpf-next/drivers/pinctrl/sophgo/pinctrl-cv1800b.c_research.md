# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv1800b.c

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv1800b.c`
- Purpose: generated Sophgo CV1800B SoC description and platform driver wrapper around the shared Sophgo/CV18xx pinctrl core.
- Important symbols: `enum CV1800B_POWER_DOMAIN` and `cv1800b_power_domain_desc[]` name the VDDIO domains; `cv1800b_get_pull_up/down()`, `cv1800b_get_oc_map()`, and `cv1800b_get_schmitt_map()` derive electrical characteristics from pin IO type plus runtime power state; `cv1800b_vddio_cfg_ops` exposes those policies to the common framework.
- Pin database: `cv1800b_pins[]` provides user-visible pin IDs/names, while `cv1800b_pin_data[]` maps each pin to power domain, IO type, mux register location, and pinconf area/registers using `CV1800_*` macros; mixed macros distinguish “function-only”, normal GPIO-capable, and dual-mux pins.
- Integration role: `cv1800b_pindata` bundles the descriptor with shared CV18xx ops (`cv1800_cfg_ops`, `cv1800_pctrl_ops`, `cv1800_pmx_ops`, `cv1800_pconf_ops`), and the driver binds through `sophgo_pinctrl_probe` on `"sophgo,cv1800b-pinctrl"`.
- Risks and study notes: electrical tables are power-state-dependent and return `-EINVAL` or `-ENOTSUPP` for unsupported combinations, so correct power-domain mapping is part of the functional contract; because the pin table is generated and register-heavy, bulk edits should be treated as data changes with high review burden rather than routine code cleanup.
