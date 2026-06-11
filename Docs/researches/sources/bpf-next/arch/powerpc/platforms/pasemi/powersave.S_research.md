# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/powersave.S

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/powersave.S`
Purpose: assembly implementation of PA Semi idle/powersave entry paths.

Important symbols/configuration: raw power opcodes (`DOZE`, `NAP`, `SLEEP`, `RVW`), common `PRE_SLEEP_SEQUENCE`, exported `idle_spin` and `idle_doze`, and `sleep_common` which disables translation/interrupt bits, optionally gates on `check_astate`, branches to the power-mode stub, then restores MSR/LR.

Dependencies: PowerPC asm macros, PA Semi cpufreq `check_astate`, `sleep_common` caller from C.

Integration role: the actual architecture-level transition into low-power mode chosen by `idle.c`.

Risks: extremely sensitive to MSR handling and stack layout. It loops forever after executing `DOZE` in `_doze`, relying on wakeup via system reset exception to recover control.

Study notes: pair with `pasemi_system_reset_exception()` in `idle.c`; the asm does not preserve `nip`, so C wake logic repairs return flow.
