# Research: sources/bpf-next/arch/loongarch/include/asm/switch_to.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/switch_to.h`
- Purpose/keys: declares low-level `__switch_to()` and wraps it with `switch_to()` that first drops FPU/LBT ownership and switches hardware breakpoints.
- Deps/role: scheduler context-switch glue between C scheduler and asm switch routine.
- Risks/notes: new-thread behavior is documented: code after `__switch_to()` is skipped for freshly forked threads, so ordering before the call is critical.
