# Research: sources/bpf-next/arch/powerpc/include/asm/livepatch.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/livepatch.h`
Minimal livepatch support hook. On `CONFIG_LIVEPATCH_64`, `klp_init_thread_info()` seeds `task_thread_info(p)->livepatch_sp` from `end_of_stack(p) + 1`; otherwise it is a stub. Integration role is per-thread livepatch stack-state initialization. Risk/study note: the `+ 1` is semantically tied to `STACK_END_MAGIC`, so stack-layout changes must preserve that assumption.
