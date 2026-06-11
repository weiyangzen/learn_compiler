# Research: sources/bpf-next/drivers/watchdog/diag288_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/diag288_wdt.c`
- Purpose: s390/z watchdog using DIAG 288 hypervisor/LPAR interface, with optional z/VM CP command and conceal option.
- Key symbols/config: module params `cmd`, `conceal`, `nowayout`; helpers `diag288()`/`diag288_str()` convert command buffer to EBCDIC uppercase; watchdog ops map start/ping/stop to `WDT_FUNC_INIT`, `CHANGE`, `CANCEL`.
- Dependencies/integration: architecture-specific interfaces `asm/diag288.h`, `asm/machine.h`; only initializes on `S390_CPU_FEATURE_D288`; allocates command buffer only for z/VM mode.
- Risks/study notes: behavior diverges between VM and LPAR, especially ping semantics (`INIT` vs `CHANGE`); command text is unsupported/meaningless on LPAR; no platform device layer, only module init/exit with direct watchdog registration.
