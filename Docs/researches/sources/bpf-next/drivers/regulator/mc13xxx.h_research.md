# Research: sources/bpf-next/drivers/regulator/mc13xxx.h

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mc13xxx.h`
- Purpose: shared private header describing MC13xxx regulator metadata, probe-private state, and descriptor-construction macros for family drivers.
- Important symbols/config: `struct mc13xxx_regulator` extends `regulator_desc` with raw register metadata (`reg`, `enable_bit`, `vsel_reg`, `vsel_shift`, `vsel_mask`); `struct mc13xxx_regulator_priv` stores the parent MFD pointer, PWGT shadow state, and flexible array of registered `rdev`s; `MC13xxx_DEFINE`, `MC13xxx_FIXED_DEFINE`, and `MC13xxx_GPO_DEFINE` generate descriptor entries from naming conventions.
- Dependencies/integration: included by MC13783/MC13892 drivers and the shared core; the macros assume enum names, register names, and bitfield macros follow a strict prefix-based pattern.
- Risks/study notes: the macro layer is compact but brittle. Small naming inconsistencies in family-specific register macros or enum IDs will silently produce wrong descriptors, so this header is central when auditing descriptor-generation bugs.
