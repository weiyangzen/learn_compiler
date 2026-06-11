# Research: sources/bpf-next/arch/s390/include/asm/ccwgroup.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/ccwgroup.h`
Purpose/role: abstraction for grouped CCW devices presented as a single logical device. Key types are `struct ccwgroup_device`, `struct ccwgroup_driver`, and helpers for registration, probing, creation, and online/offline transitions.

Dependencies/integration: bridges CCW devices into a higher-level device model with flexible-array member `cdev[]`. Study note: online/offline transitions are concurrency-sensitive through `onoff` and `reg_mutex`, and `dev_is_ccwgroup()` compiles to a constant false when the config is off.
