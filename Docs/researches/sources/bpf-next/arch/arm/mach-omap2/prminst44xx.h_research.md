# Research: sources/bpf-next/arch/arm/mach-omap2/prminst44xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prminst44xx.h`
- Purpose: prototypes for the partition-aware PRM instance access layer.
- Important symbols: `PRM_INSTANCE_UNKNOWN`, getter/setter for `prm_dev_inst`, raw instance accessors, reset helpers, and `omap_prm_base_init()`.
- Dependencies/integration: included by OMAP4-style PRM backends and other code that needs direct partitioned PRM access.
- Risks/study notes: header explicitly notes these low-level functions are exported as a compromise, implying layering is not ideal.
