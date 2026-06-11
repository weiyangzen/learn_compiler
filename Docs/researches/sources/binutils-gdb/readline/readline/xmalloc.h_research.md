# Research: sources/binutils-gdb/readline/readline/xmalloc.h

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/xmalloc.h`
- Purpose: shared allocator declarations and compatibility typedefs.
- Important symbols/config: include guard, `READLINE_LIBRARY`-dependent include path for `rlstdc.h`, legacy `PTR_T` typedef, and prototypes for `xmalloc`, `xrealloc`, `xfree`.
- Dependencies/integration: included widely across Readline sources to normalize allocation API and pointer typing across older C dialects.
- Risks: legacy `PTR_T` compatibility baggage can obscure actual types; `xrealloc` is prototyped with `void *` while older code still uses `PTR_T`.
- Study notes: treat this as the allocator contract surface rather than a logic-bearing file.
