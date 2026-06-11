# Research: sources/bpf-next/arch/alpha/lib/Makefile

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/Makefile`
- Purpose: selects and builds Alpha-specific lib routines, including EV6/EV67 optimized variants.
- Important symbols/config: `ev6-$(CONFIG_ALPHA_EV6)` and `ev67-$(CONFIG_ALPHA_EV67)` prefix selection; `lib-y` lists core arithmetic/memory/string/FP/SRM helpers; division objects reuse one source with `AFLAGS___div*.o`.
- Dependencies/integration/risk: build-time CPU tuning is filename-based, so symbol compatibility between generic and optimized objects matters; `divide.S` is assembled multiple ways from one source, making flag correctness critical.
