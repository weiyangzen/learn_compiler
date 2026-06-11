# Research: sources/bpf-next/arch/m68k/include/asm/current.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/current.h`
- Defines how `current` is obtained: on MMU systems it is a dedicated register variable in `%a2`; on no-MMU systems it is derived from `current_thread_info()->task`. It also exposes `current_stack_pointer` bound to `%sp`.
- Integration role is ubiquitous task-context access. Study note: the MMU path reserves a general register globally, which informs the assembly entry code and calling conventions elsewhere in the arch.
