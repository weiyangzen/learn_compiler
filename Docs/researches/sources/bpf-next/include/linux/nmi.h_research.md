# Research: sources/bpf-next/include/linux/nmi.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nmi.h`
- Purpose: watchdog/lockup-detector and NMI backtrace control surface.
- Key symbols: lockup init/touch APIs, watchdog state bits, hardlockup perf/hrtimer helpers, `touch_nmi_watchdog()`, backtrace trigger helpers.
- Dependencies/integration: heavily config-conditional and partly arch-supplied via `asm/nmi.h`.
- Risks/study notes: many APIs degrade to stubs depending on config; note the typo-preserved `WATCHDOG_SOFTOCKUP_ENABLED` naming in macros.
