# Research: sources/bpf-next/arch/powerpc/platforms/pseries/vas.h

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/vas.h`
Defines the pseries-private VAS constants, migration actions, feature types, packed HV capability/window structs, runtime `vas_caps`, and `pseries_vas_window`. It is the ABI-sensitive glue between `vas.c`, sysfs helpers, and generic `asm/vas.h`; study the packed/aligned HV layouts and window status/credit accounting fields first.
