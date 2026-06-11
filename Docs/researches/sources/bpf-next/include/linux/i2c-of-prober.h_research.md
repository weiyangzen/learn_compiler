# Research: sources/bpf-next/include/linux/i2c-of-prober.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i2c-of-prober.h`
Purpose: OF-dynamic helper for probing optional I2C-connected components whose presence/resources are described in firmware and may require temporary power/reset sequencing. Important symbols: `struct i2c_of_probe_ops`, `i2c_of_probe_cfg`, `i2c_of_probe_component()`, plus the “simple” helper option/context structs and callbacks (`i2c_of_probe_simple_*`) behind `CONFIG_OF_DYNAMIC`. Dependencies/integration: integrates device tree nodes, optional regulator/GPIO sequencing, and component discovery on an I2C bus without binding permanently managed resources to the probing device. Risks/study notes: comments explicitly forbid using `dev` for devres ownership inside callbacks; `cleanup_early` vs `cleanup` split is easy to get wrong because one path releases exclusive resources before actual component probe and the other handles no-match/final cleanup.
