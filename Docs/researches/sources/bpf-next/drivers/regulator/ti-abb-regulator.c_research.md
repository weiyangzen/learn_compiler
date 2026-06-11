# Research: sources/bpf-next/drivers/regulator/ti-abb-regulator.c

Source group: `group-003133-cc117772833c`
Grouped report: `Docs/researches/groups/group-003133-cc117772833c_research.md`

## `sources/bpf-next/drivers/regulator/ti-abb-regulator.c`
Purpose: TI SoC Adaptive Body Bias regulator driver that maps regulator voltage selectors to ABB operating points (`TI_ABB_NOMINAL_OPP`, `FAST`, `SLOW`) and optionally efuse-driven LDO VBB overrides. Key symbols are `struct ti_abb`, `struct ti_abb_reg`, `ti_abb_set_opp()`, `ti_abb_init_table()`, and the three register-layout variants in `ti_abb_of_match`; DT properties like `ti,abb_info`, `ti,settling-time`, `ti,clock-cycles`, `ti,tranxdone-status-mask`, and optional LDO/efuse masks are mandatory to make it work. Dependencies/integration: platform driver, MMIO, clk API, OF regulator init data, and regulator core with table-based voltages; probe builds a synthetic `regulator_desc`, registers it, and enables SR2. Risks/study notes: transition ordering around `ti_abb_program_ldovbb()` is explicitly glitch-sensitive; `current_info_idx == -EINVAL` means bootloader state is unknown; efuse parsing assumes 6-tuples and will reject invalid `opp_sel` values.
