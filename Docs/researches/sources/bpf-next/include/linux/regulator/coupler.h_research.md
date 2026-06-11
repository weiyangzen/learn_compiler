# Research: sources/bpf-next/include/linux/regulator/coupler.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/coupler.h`
Purpose: extension API for coupling multiple regulators whose voltages must be balanced together. It lets custom couplers plug attach/detach/balance logic into the regulator core.

Important symbols/config: `struct regulator_coupler` and helpers like `regulator_check_consumers()`, `regulator_set_voltage_rdev()`, and `regulator_do_balance_voltage()`. `balance_voltage()` runs while coupled regulators are held under the consumer lock.

Dependencies/integration: tightly coupled to `struct regulator_dev` internals and suspend-state-aware balancing. Under `!CONFIG_REGULATOR`, helpers stub out to `-EINVAL`/0.

Risks/study notes: coupler callbacks own correctness for cross-rail constraints; the header explicitly says generic balancing is only used if no custom callback is supplied.
