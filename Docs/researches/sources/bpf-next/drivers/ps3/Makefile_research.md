# Research: sources/bpf-next/drivers/ps3/Makefile

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/ps3/Makefile`
Purpose: build map for PS3-specific drivers. Important configuration: `ps3-vuart`, `ps3av_mod`, system manager, storage lib, and logical performance monitor are all independently gated by config options. Integration/risk/study notes: the files in this work item are a small interconnected subset; `ps3-sys-manager` depends on `ps3-vuart`, while `ps3-lpm` is separate.
