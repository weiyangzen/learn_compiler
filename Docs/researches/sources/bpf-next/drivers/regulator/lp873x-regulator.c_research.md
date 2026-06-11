# Research: sources/bpf-next/drivers/regulator/lp873x-regulator.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/lp873x-regulator.c`
Platform regulator driver for LP873x with two bucks and two LDOs, using linear-range descriptors and current-limit support on bucks. Core symbols are the `LP873X_REGULATOR` macro, `lp873x_buck_set_ramp_delay()` mapping requested slew rates to encoded register values, and the shared regulator array carrying both voltage and current-limit metadata. It depends on parent `struct lp873x` state from the MFD, regmap bitfield definitions, and standard helper ops for most functionality; integration registers all four rails against the child platform device. Risk note: `lp873x_buck_set_ramp_delay()` writes back through `rdev->constraints`, so it assumes constraints are initialized; the driver also rewrites `config.dev->of_node` to the parent node, which is intentional but easy to miss when debugging DT matching.
