# Research: sources/bpf-next/drivers/regulator/userspace-consumer.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/userspace-consumer.c`
- Purpose: creates a userspace-facing consumer device that can bulk-enable/disable one or more existing regulators through sysfs.
- Key symbols/config: `userspace_consumer_data` stores `enabled`, `no_autoswitch`, and `regulator_bulk_data`; sysfs attributes `name` and `state` are created manually, with OF fallback creating a single `"vout"` supply and forcing `no_autoswitch = true`.
- Integration, risks, study notes: depends on regulators being obtainable with `devm_regulator_bulk_get_exclusive()` and optionally on platform data `regulator_userspace_consumer_data`; the driver models only a binary enabled/disabled state and seeds it from `pdata->supplies[0].consumer`, so multi-supply state can be lossy; invalid sysfs writes log errors but still return `count`, which hides failure from userspace.
