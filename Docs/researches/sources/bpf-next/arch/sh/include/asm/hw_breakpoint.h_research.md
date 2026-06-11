# Research: sources/bpf-next/arch/sh/include/asm/hw_breakpoint.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/hw_breakpoint.h`
- Purpose/key symbols: Hardware breakpoint ABI for SH UBC-backed perf breakpoints. Defines `arch_hw_breakpoint`, SH-specific type/length flags, controller descriptor `sh_ubc`, slot count (`HBP_NUM`), and perf integration prototypes.
- Dependencies/integration/risks: Depends on uapi breakpoint layout, perf, notifier, and optional clock gating. Risks are low channel count, SH-specific len/type bit encodings, and tight coupling to perf breakpoint parsing/install code.
