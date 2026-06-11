# Research: sources/bpf-next/drivers/watchdog/booke_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/booke_wdt.c`
- Purpose: PowerPC Book-E watchdog using Book-E timer control/status SPRs and cross-CPU programming so each core’s watchdog state matches.
- Key symbols/config: module params `booke_wdt_enabled`, `booke_wdt_period`, `nowayout`; `period_to_sec()` / `sec_to_period()` convert Book-E watchdog period encoding; `on_each_cpu()` is used for set/ping/enable/disable paths.
- Dependencies/integration: architecture-specific headers `asm/reg_booke.h`, `asm/time.h`; single static `watchdog_device` registered at module init, not platform-bound; max timeout differs for `CONFIG_PPC_E500`.
- Risks/study notes: watchdog programming is per-CPU and must succeed coherently; disable is really “clear enable bits / maximize effective disable” because some control bits are sticky; timeout math differs materially between E500 and non-E500, so period interpretation is architecture-sensitive.
