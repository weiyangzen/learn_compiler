# Research: sources/bpf-next/include/linux/platform_data/x86/p2sb.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/p2sb.h`
Purpose: access helper API for Intel P2SB bridge BAR discovery. Key symbol: `p2sb_bar()` with built-in-config gating and `-ENODEV` stub otherwise. Integration role is abstracting optional platform support for sideband MMIO window lookup. Risks/study: callers must handle `-ENODEV` cleanly when feature is not built in.
