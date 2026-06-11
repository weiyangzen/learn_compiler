# Research: sources/bpf-next/arch/mips/ath25/board.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath25/board.c`
Purpose: shared ATH25 machine frontend for config-data discovery, generic boot hooks, memory/time/IRQ dispatch handoff, and machine halt behavior.

Important symbols/configuration: `ath25_irq_dispatch` function pointer is populated by SoC backend; `ath25_find_config()` scans flash for board config and radio data, copies them to RAM, and repairs obviously broken board data when possible; `plat_mem_setup()`, `plat_time_init()`, and `arch_init_irq()` delegate to `ar5312` or `ar2315` backends; `plat_irq_dispatch()` calls the backend dispatcher.

Dependencies: both SoC backends, ATH25 board-data structures, raw flash MMIO scanning, and MIPS setup hooks.

Integration role: top-level ATH25 architecture entry; everything else hangs off this selection layer.

Risks: flash heuristics for broken board data and radio-data offsets are conservative but not authoritative; recovered MAC addresses may be randomized if board data is empty; `ath25_halt()` just disables IRQs and becomes unreachable.

Study notes: `ath25_find_config()` is the key non-DT board-discovery mechanism and affects WMAC registration and MAC address population.
