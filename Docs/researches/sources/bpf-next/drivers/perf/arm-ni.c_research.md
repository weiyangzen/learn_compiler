# Research: sources/bpf-next/drivers/perf/arm-ni.c

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm-ni.c`
- Purpose: perf PMU driver for Arm NI-700/related NoC PMUs. It discovers a hierarchy of voltage/power/clock domains and component domains, registers one perf PMU per component domain (`CD`), and multiplexes unit event selectors plus CD-global counters.
- Important symbols/configuration: `struct arm_ni`, `arm_ni_cd`, `arm_ni_unit`, `arm_ni_node`; config ABI uses `type`, `nodeid`, `eventid` packed in `attr.config`; `arm_ni_get_pmusel()` finds unit-specific PMU select registers; `arm_ni_init_cd()` builds each PMU instance and unit catalog.
- Dependencies/integration: platform + OF/ACPI matching, perf uncore callbacks, shared IRQ handling with `irq_friend`, CPU hotplug migration, MMIO discovery through child-pointer registers. Sysfs events are generic by NI node class and only shown when a non-secure accessible unit of that type exists.
- Risks/constraints: event validation is shallow beyond type/node existence and counter count; unit access is probed by writing `1` to `pmusela`, which assumes benign semantics; shared IRQ chaining and `cd->id` indexing assume stable hardware domain numbering; 7xx versus non-7xx register layout differences are carried in `hw.flags`.
- Study notes: counter programming is simpler than CMN: each event counter binds directly to a CD PMU counter and a unit-local `pmusela` byte lane; cycle count uses dedicated index `31`; discovery loops walk three hierarchy levels and pre-count `num_cds` before allocating the flexible array.
