# Research: sources/bpf-next/drivers/dpll/zl3073x/flash.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/flash.c`
Purpose: low-level flash-mode control and image programming primitives used by devlink flash update. Important symbols: `zl3073x_flash_mode_enter()/leave()`, `zl3073x_flash_download()`, `zl3073x_flash_cmd_wait()`, `zl3073x_flash_sectors()`, `zl3073x_flash_page()`, `zl3073x_flash_page_copy()`, and hard-coded pre/post/reset HW-register sequences. Integration/risk: depends on raw HW-register access helpers from `core`; this is high-risk code because it changes device execution mode, uses timing/polling and interrupt checks, and encodes opaque magic sequences that are effectively hardware ABI.
