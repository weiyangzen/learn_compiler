# Research: sources/bpf-next/drivers/s390/char/Makefile

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/Makefile`
- Purpose: build wiring for s390 character drivers and related module/object composition.
- Important symbols/config: special flags for `sclp_early_core.o` disable tracing/instrumentation and add `-D__NO_FORTIFY`; object lists for raw/console 3270, 3215, SCLP, tape, VM, UV, HMC, crash-dump pieces.
- Dependencies/integration: ties Kconfig symbols to objects/modules; groups multi-object modules like `tape_s390.o` and `hmcdrv.o`.
- Risks/study notes: `sclp_early_core.o` is intentionally built outside several hardening/observability paths, which is expected for early boot but relevant when debugging or auditing.
