# Research: sources/bpf-next/drivers/pinctrl/pinctrl-lantiq.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-lantiq.c`
- Purpose: generic Lantiq pinctrl core shared by SoC-specific drivers. It provides group/function enumeration, DT parsing, mux validation, and registration glue around a SoC-supplied `ltq_pinmux_info`.
- Important symbols/config: `ltq_pctrl_ops`, `ltq_pmx_ops`, DT parser helpers around `lantiq,pins`, `lantiq,groups`, `lantiq,function`, and config packing via `LTQ_PINCONF_PACK`; mux matching is done by `match_mfp()`, `match_mux()`, and `match_group_mux()`.
- Dependencies/integration: depends on `pinctrl-lantiq.h` data tables and a SoC callback `apply_mux()`. `ltq_pinctrl_register()` fills `pctlops`/`pmxops` into the caller’s `pinctrl_desc` and binds the `ltq_pinmux_info` as drvdata.
- Risks/study notes: DT map construction allocates per-entry config arrays with `kmemdup()` but does not visibly NULL-check them; `ltq_pmx_set()` passes the matched MFP-table index to `apply_mux()`, which is a subtle contract and not the raw pin number.
