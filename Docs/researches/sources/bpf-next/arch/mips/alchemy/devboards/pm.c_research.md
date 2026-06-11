# Research: sources/bpf-next/arch/mips/alchemy/devboards/pm.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/devboards/pm.c`
Purpose: optional userspace-facing suspend control for Alchemy devboards through `/sys/power/db1x/*`.

Important symbols/configuration: tracks `db1x_pm_sleep_secs`, `db1x_pm_wakemsk`, `db1x_pm_last_wakesrc`; `db1x_pm_enter()` saves/restores CPLD registers, programs GPIO/timer wake sources, sets `TOYMATCH2`, and calls `au_sleep()`; sysfs attributes expose GPIO0-7 wake bits, timer enable, timeout, raw `wakemsk`, and last wake source; `pm_init()` installs `platform_suspend_ops`.

Dependencies: suspend core, BCSR helpers, Alchemy wake/TOY registers, GPIO wake enable, and the core sleep path from `common/power.c`.

Integration role: example board PM policy layer on top of generic Alchemy suspend primitives.

Risks: interface trusts userspace writes directly into wake-mask policy; wake-mask raw writes are only masked with `0x3f`; BCSR save/restore range depends on whether the board has CPLD interrupt registers.

Study notes: useful for understanding how low-level `au_sleep()` is consumed by board-level suspend orchestration.
