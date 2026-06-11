# Research: sources/bpf-next/lib/test_ubsan.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_ubsan.c`
Purpose: trigger a curated set of UBSAN-detectable undefined behaviors so sanitizer instrumentation can be validated.

Important symbols/configuration: each `test_ubsan_*()` function performs one class of UB and logs which `CONFIG_UBSAN_*` knob is relevant via `UBSAN_TEST()`. `test_ubsan_array[]` lists cases run at init; `skip_ubsan_array[]` documents tests omitted because they Oops the module.

Dependencies/integration: depends on UBSAN-enabled builds to be meaningful; otherwise functions still execute but only the printk context remains.

Risks: intentionally performs UB, so behavior depends on sanitizer coverage and kernel config. Some cases are excluded specifically because they crash too hard for this module harness.

Study notes: this is essentially a trigger inventory: signed overflow, shift UB, bounds, invalid bool/enum loads, and misalignment are all covered in isolated helpers.
