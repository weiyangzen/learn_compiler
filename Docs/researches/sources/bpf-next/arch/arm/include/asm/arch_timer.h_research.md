# Research: sources/bpf-next/arch/arm/include/asm/arch_timer.h

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/include/asm/arch_timer.h`
Purpose: ARM architectural timer accessors for 32-bit ARM.

Important symbols/configuration: CP15 register read/write helpers `arch_timer_reg_write_cp15()`, `arch_timer_reg_read_cp15()`, counter reads `__arch_counter_get_cntpct/cntvct`, `arch_timer_get_cntfrq()`, kernel control register accessors, and event stream feature helpers manipulating `elf_hwcap`.

Dependencies/integration: Active under `CONFIG_ARM_ARCH_TIMER`; wraps standard `clocksource/arm_arch_timer.h` interfaces for ARM32 CP15 access.

Risks/study notes: Uses `BUILD_BUG()` in switch defaults to enforce only supported regs/access classes. Stable and unstable counter reads are identical here because ARM32 does not model timer errata in this header.
