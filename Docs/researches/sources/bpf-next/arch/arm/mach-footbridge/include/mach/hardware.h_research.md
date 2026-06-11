# Research: sources/bpf-next/arch/arm/mach-footbridge/include/mach/hardware.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/include/mach/hardware.h`
- Purpose: FootBridge/EBSA285 hardware address map and board GPIO/CPLD definitions.
- Important symbols: virtual base/size constants for XBus/CSR/PCI windows, `XBUS_SWITCH*` macros, PIC port addresses, NetWinder GPIO/CPLD bit definitions.
- Dependencies/integration/risk: foundational ABI for many source files; duplicated direct-access macros mean address changes or misuse would have broad impact.
