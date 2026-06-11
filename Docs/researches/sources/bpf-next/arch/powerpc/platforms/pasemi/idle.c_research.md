# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/idle.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/idle.c`
Purpose: selects and installs PA Semi idle/powersave behavior plus system-reset wake handling.

Important symbols/configuration: sleep mode table (`spin`, `doze`), `pasemi_system_reset_exception()` which turns wakeup system resets into recoverable returns and restores astate, `pasemi_idle_init()` installing `ppc_md.power_save`, and `early_param("idle", idle_param)` for mode selection.

Dependencies: PA Semi asm idle entry points from `pasemi.h`, CPU frequency hooks when enabled, exception register helpers.

Integration role: machine-late init hook that converts platform-specific low-power mechanics into the generic idle loop.

Risks: only two modes exposed; without cpufreq, powersaving is disabled silently to spin. Correctness depends on `SRR1_WAKEMASK` interpretation and external astate machinery.

Study notes: pair with `powersave.S`; C selects the mode and handles wakeup exceptions, asm performs the actual MSR/power instruction sequence.
