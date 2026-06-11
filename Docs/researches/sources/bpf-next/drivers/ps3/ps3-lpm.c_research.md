# Research: sources/bpf-next/drivers/ps3/ps3-lpm.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/ps3/ps3-lpm.c`
Purpose: PS3 Logical Performance Monitor driver exposing hypervisor-backed PMU control, counters, signal routing, bookmarks, and trace-buffer access through exported helper APIs. Important symbols: `struct ps3_lpm_priv`, static singleton `lpm_priv`, `ps3_lpm_open()/close()`, counter read/write helpers, `ps3_enable_pm()/disable_pm()`, `ps3_lpm_copy_tb*()`, and many `ps3_set_*` exported control functions.

Dependencies/integration: tightly coupled to PS3 LV1 hypercalls (`lv1_*`), Cell PMU definitions, PS3 system bus enumeration, and global exported APIs used elsewhere in PS3 performance tooling. Risks/study notes: singleton design means only one instance/device is supported; many exported entry points assume `lpm_priv` exists and will `BUG()` or dereference it; write-only hardware registers are mirrored in software shadow state; trace-buffer cache alignment rules are strict and enforced in `ps3_lpm_open()`.
