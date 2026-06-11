# Research: sources/bpf-next/include/uapi/linux/nubus.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/nubus.h`
Purpose: legacy NuBus identification/resource catalog for drivers and userspace tools. The file is mostly enums for board categories, device/software/hardware IDs, and ROM resource IDs (`nubus_category`, `nubus_drsw`, `nubus_drhw`, `nubus_res_id` and category-specific variants), with only `<linux/types.h>` as a dependency. Risks/study: this is a data dictionary rather than an active protocol; correctness depends on matching historical ROM tuples and resource IDs exactly, and comments are part of the practical lookup guide.
