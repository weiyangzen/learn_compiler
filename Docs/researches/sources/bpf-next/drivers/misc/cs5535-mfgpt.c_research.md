# Research: sources/bpf-next/drivers/misc/cs5535-mfgpt.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/cs5535-mfgpt.c`
- Purpose: Platform driver exposing AMD Geode CS5535/CS5536 multi-function general-purpose timers.
- Important symbols/config:
  - Module param `mfgptfix` controls timer reset workaround mode (`0`, undocumented MSR reset `1`, soft reset `2`).
  - Exported timer API: `cs5535_mfgpt_alloc_timer`, `free_timer`, `read`, `write`, `toggle_event`, `set_irq`.
  - `scan_timers()` inspects `MFGPT_REG_SETUP` to mark available timers.
- Dependencies/integration:
  - Uses MSRs (`rdmsr/wrmsr`), I/O ports, and a singleton `cs5535_mfgpt_chip`.
  - Intended as shared infrastructure for other Geode drivers.
- Risks:
  - Global singleton design means no per-device isolation.
  - Reset mode `1` explicitly uses undocumented hardware behavior.
  - `soft_reset()` constructs temporary timers without initializing `.chip`, but only calls event-toggle paths that do not dereference it.
- Study notes: The exported API is the main contract; probe only sets up shared state and discovers free timers.
