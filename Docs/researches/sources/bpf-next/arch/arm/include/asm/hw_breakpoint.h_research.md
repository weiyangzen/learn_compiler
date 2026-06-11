# Research: sources/bpf-next/arch/arm/include/asm/hw_breakpoint.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hw_breakpoint.h`
Purpose: ARM hardware breakpoint/watchpoint ABI and helper declarations. Important content includes `arch_hw_breakpoint_ctrl` encoding, `arch_hw_breakpoint`, encode/decode helpers, debug-architecture constants, watchpoint/breakpoint type/length constants, DSCR bits, CP14 debug-register accessor macros, and installation/parsing APIs. Depends on perf and task structures when `CONFIG_HAVE_HW_BREAKPOINT` is enabled. Risks/study: register encoding is packed and hardware-architecture-dependent, so generic perf code must go through these helpers.
