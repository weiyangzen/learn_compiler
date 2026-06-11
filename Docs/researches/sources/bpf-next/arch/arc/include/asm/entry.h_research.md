# Research: sources/bpf-next/arch/arc/include/asm/entry.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/entry.h`
Top-level entry abstraction. It selects `entry-compact.h` or `entry-arcv2.h`, wraps callee-saved user/kernel save/restore, provides task-stack/current-task assembly helpers, and declares C entry handlers like `do_page_fault`, `do_signal`, and misalignment traps. Integration role is the shared interface between arch assembly and C trap code. Study note: this is the central map of what low-level handlers must eventually call.
