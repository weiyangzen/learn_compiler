# Research: sources/bpf-next/arch/mips/alchemy/common/sleeper.S

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/sleeper.S`
Purpose: assembly suspend/resume stubs that put Au1xxx memory controllers and CPU into sleep and restore minimal execution context on wake.

Important symbols/configuration: `SETUP_SLEEP` saves GPRs and selected CP0 registers, flushes cache via `__flush_cache_all`, and programs boot ROM scratch regs with SP and wake return address; `DO_SLEEP` writes system sleep/power registers; `alchemy_sleep_au1000`, `alchemy_sleep_au1550`, `alchemy_sleep_au1300` contain SoC-family-specific SDRAM self-refresh/clock-disable sequences; `alchemy_sleep_wakeup` restores CP0/GPR state and calls `au1x00_fixup_config_od`.

Dependencies: low-level MIPS register definitions, boot ROM scratch register conventions, and C-side callers in `power.c`.

Integration role: final low-power transition code after C-side PM has saved higher-level configuration; wake returns directly into kernel context through `alchemy_sleep_wakeup`.

Risks: highly hardware-specific magic offsets and sequences; correctness depends on instructions being cached before memory sleep; only a subset of CPU state is preserved here, assuming standard kernel suspend context around it.

Study notes: the three sleep backends mostly differ in SDRAM controller programming. The scratch-register handoff is the key wakeup mechanism.
