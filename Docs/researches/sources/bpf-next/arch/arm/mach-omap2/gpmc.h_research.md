# Research: sources/bpf-next/arch/arm/mach-omap2/gpmc.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/gpmc.h`
- Purpose: compatibility shim that only includes `<linux/omap-gpmc.h>`.
- Integration role: keeps old mach-omap2 includes building while warning this header should disappear in DT-only mode.
- Study notes: no local ABI beyond the include.
