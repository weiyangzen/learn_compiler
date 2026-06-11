# Research: sources/bpf-next/arch/microblaze/kernel/exceptions.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/exceptions.c`
C-side exception policy: `die()`, `_exception()`, `sw_exception()`, and `full_exception()` translate hardware exception types into fatal kernel paths or user signals. It depends on `struct pt_regs`, signal helpers, and cache flush APIs; study notes are the explicit FPU `fsr` remapping, user/kernel split, and the software-breakpoint path flushing both D/I cache around the trap site.
