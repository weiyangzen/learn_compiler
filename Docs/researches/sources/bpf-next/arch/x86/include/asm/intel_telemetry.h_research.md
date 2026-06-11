# Research: sources/bpf-next/arch/x86/include/asm/intel_telemetry.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/intel_telemetry.h`
Declares Intel SoC telemetry enums, event-log/config structures, platform configuration container, core ops vtable, and public telemetry helper APIs. It integrates platform telemetry backends with a shared consumer-facing interface; risks are shared mutable platform state and firmware/platform-specific meaning of event IDs and verbosity.
