# Research: sources/bpf-next/drivers/w1/w1_internal.h

Source group: `group-003511-821960f945a0`
Grouped report: `Docs/researches/groups/group-003511-821960f945a0_research.md`

## `sources/bpf-next/drivers/w1/w1_internal.h`
Purpose: private header tying the W1 core implementation together. Important contents are slave flag bits, `struct w1_async_cmd`, forward declarations for search/attach/detach/family operations, and exported core globals like `w1_masters`, `w1_mlock`, and `w1_flock`. Dependencies are `linux/w1.h` plus mutex/completion support. Integration role: internal contract across `w1.c`, `w1_int.c`, `w1_family.c`, and `w1_io.c`. Study note: the header makes the split between public API (`linux/w1.h`) and private core internals explicit; family/master drivers outside the core should not depend on this file.
