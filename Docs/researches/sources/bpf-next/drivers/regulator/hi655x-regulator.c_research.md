# Research: sources/bpf-next/drivers/regulator/hi655x-regulator.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/hi655x-regulator.c`
Hi655x PMIC driver for a limited subset of LDOs with a custom enable/status model. `struct hi655x_regulator` carries separate disable and status registers because disable is not a normal masked clear; `hi655x_is_enabled()` reads `status_reg`, while `hi655x_disable()` writes directly to `disable_reg`. Dependencies are the parent `hi655x_pmic` regmap and generic voltage selector helpers; integration is a static `regulators[]` array mixing table and linear descriptors. Risks are that `hi655x_is_enabled()` ignores `regmap_read()` errors and shared selector registers (`LDO7`/`LDO10` both use `0x78`) require the descriptor table to match hardware exactly.
