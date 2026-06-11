# Research: sources/bpf-next/arch/x86/include/asm/hw_breakpoint.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/hw_breakpoint.h`
Defines x86 hardware-breakpoint encoding (`len`, `type`, DR7 helpers), arch breakpoint descriptor, and PMU-facing install/uninstall APIs. It bridges ptrace/perf generic breakpoint machinery to DR register semantics; key risks are exact DR7 encoding/decoding and architecture-specific length support differences, especially 8-byte breakpoints on x86_64 only.
