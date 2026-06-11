# Research: sources/bpf-next/drivers/cpufreq/elanfreq.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/elanfreq.c`
- Purpose: cpufreq driver for AMD Elan using direct indexed I/O register programming.
- Important symbols: `elan_multiplier[]`, `elanfreq_table[]`, module param `max_freq`, `elanfreq_get_cpu_frequency()`, `elanfreq_target()`, `elanfreq_cpu_init()`.
- Hardware path: reads/writes chipset setup registers `REG_CSCIR`/`REG_CSCDR`, toggles hyperspeed mode, and uses a static frequency table whose entries may be invalidated above `max_freq`.
- Dependencies: x86 CPU identification, I/O port access, generic frequency-table verification.
- Integration role: no-auto-dynamic-switching driver using `target_index`; intended for a narrow legacy CPU family.
- Risks: mutates the static `elanfreq_table` in place during init, so it assumes a single applicable CPU/system context. Timing is enforced with fixed `udelay()` calls and IRQ disabling around port I/O.
- Study notes: frequencies must remain in ascending order because table validation and indexing depend on it.
