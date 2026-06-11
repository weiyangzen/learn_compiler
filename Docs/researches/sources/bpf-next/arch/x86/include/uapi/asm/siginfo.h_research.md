# Research: sources/bpf-next/arch/x86/include/uapi/asm/siginfo.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/siginfo.h`
Purpose: x86 siginfo ABI adjustments, mainly for x32 clock type/alignment. Important symbols: `__ARCH_SI_CLOCK_T`, `__ARCH_SI_ATTRIBUTES` under x32. Dependencies/integration: feeds `asm-generic/siginfo.h` with arch overrides. Risks/study notes: only x32 differs; alignment mismatches here would break signal ABI.
