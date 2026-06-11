# Research: sources/bpf-next/arch/arm64/lib/copy_template.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/copy_template.S`
Shared copy engine included by both user-copy directions. It implements size classes, source alignment handling, optional MOPS copy via caller-provided `cpy1`, and a 64-byte pipelined bulk loop; the caller supplies faulting/non-faulting load/store macros. This file is the core algorithmic dependency behind `copy_from_user.S`/`copy_to_user.S`; study notes: its comments explain why copy order is chosen to keep `memmove`-style overlap safety properties.
