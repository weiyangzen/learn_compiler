# Research: sources/bpf-next/arch/mips/alchemy/common/power.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/power.c`
Purpose: top-level Alchemy sleep entry helper that snapshots/restores core system registers around CPU-family-specific suspend assembly.

Important symbols/configuration: `save_core_regs()` captures clock/PLL, pinmux, and static memory-controller state; `restore_core_regs()` restores them, skipping `CPUPLL` if `au1xxx_cpu_has_pll_wo()` says the PLL register is write-only; `au_sleep()` chooses `alchemy_sleep_au1000()`, `alchemy_sleep_au1550()`, or `alchemy_sleep_au1300()` by CPU type.

Dependencies: Alchemy system/static-memory register accessors (`alchemy_rdsys`, `alchemy_rdsmem`, `alchemy_wrsys`, `alchemy_wrsmem`) and the assembly entry points from `sleeper.S`.

Integration role: used by higher-level suspend logic, notably devboard PM code, as the architecture-specific “actually enter low-power state” call.

Risks: only “core” registers are preserved here; peripherals are expected to participate via their own PM paths; no default case in the CPU-type switch means unknown CPUs silently skip sleep backend selection.

Study notes: the restore ordering matters: PLL/clock domains first, then pinmux/static memory. Read with `sleeper.S` to understand what state is saved in C vs assembly.
