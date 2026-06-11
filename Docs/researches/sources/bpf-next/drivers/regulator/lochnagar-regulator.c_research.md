# Research: sources/bpf-next/drivers/regulator/lochnagar-regulator.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/lochnagar-regulator.c`
Cirrus Lochnagar board regulator driver for `MICVDD`, two mic-bias rails, and `VDDCORE`. Key points are linear-range descriptors, custom mic-bias enable/disable wrappers that lock `analogue_config_lock` and call `lochnagar_update_config()`, and `lochnagar_micbias_of_parse()` which writes board-specific micbias source routing from DT before registration completes. It depends on the parent `struct lochnagar`, board register definitions, OF match data that directly selects one descriptor per child device, and generic regmap helpers. Risks are mostly integration-related: board configuration writes happen during DT parse callbacks, so failures abort registration; mic-bias supplies are enable-only with no voltage control; and correct behavior depends on the parent lock/config update mechanism being shared consistently.
