# Research: sources/bpf-next/arch/powerpc/include/asm/xics.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/xics.h`
Purpose: common definitions for XICS interrupt controllers (ICP/ICS), per-CPU priority stack management, and initialization hooks across native/RTAS/OPAL variants. Dependencies/integration: spans IRQ domains, SMP IPIs, per-CPU CPPR tracking, and platform-specific controller backends; risk/study note: `xics_push_cppr()`/`xics_pop_cppr()` maintain nested interrupt priorities with a very small fixed stack, so overflow/underflow warnings matter.
