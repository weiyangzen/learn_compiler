# Research: sources/bpf-next/include/linux/regulator/userspace-consumer.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/regulator/userspace-consumer.h`
Purpose: userspace-consumer regulator line configuration header. `struct regulator_userspace_consumer_data` binds a named logical consumer to bulk supplies and initial policy flags (`init_on`, `no_autoswitch`). Dependencies are intentionally light and rely on forward declarations for supply structs. Integration role is between platform data and the userspace-consumer driver that exposes controllable rails to userspace; risk comes from lifecycle/policy ambiguity, especially with `no_autoswitch` and multi-supply consumers.
