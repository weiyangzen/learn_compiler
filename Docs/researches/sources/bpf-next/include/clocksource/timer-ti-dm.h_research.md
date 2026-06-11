# Research: sources/bpf-next/include/clocksource/timer-ti-dm.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/clocksource/timer-ti-dm.h`
Purpose: shared register definitions and basic types for OMAP dual-mode timers. Key symbols/config: source selectors, interrupt bits, trigger types, hardware capability flags, empty `struct omap_dm_timer`, `omap_dm_timer_modify_idlect_mask()`, and a large set of v1/v2 register offsets and control/write-pending bits. Dependencies/integration: feeds timer driver code and SoC support code that need exact register layout knowledge across IP versions. Risks/study notes: comments explicitly separate `iobase` vs `func_base` layouts for v1/v2; consumers must respect posted-write pending bits to avoid lost register updates.
