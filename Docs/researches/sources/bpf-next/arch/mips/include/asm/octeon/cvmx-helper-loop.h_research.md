# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-loop.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-loop.h`
- Purpose: helper API for LOOP interface discovery and enablement.
- Important symbols: extern `__cvmx_helper_loop_probe`, `__cvmx_helper_loop_enable`; inline `__cvmx_helper_loop_enumerate(int)` always returns `4`.
- Dependencies/integration: consumed by the generic helper layer via mode dispatch.
- Risks/study notes: hardcoded enumeration of four LOOP ports is notable; actual probe may still disable via zero return, but enumeration is not dynamic in this header.
