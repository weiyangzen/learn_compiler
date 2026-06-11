# Research: sources/bpf-next/arch/s390/include/asm/current.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/current.h`
Purpose/role: architecture implementation of `current`. `get_current()` loads `lowcore.current_task` using an `ALTERNATIVE` patch that can switch between base and alternate lowcore addresses.

Dependencies/integration: depends on lowcore layout, machine feature `MFEATURE_LOWCORE`, and the alternative-instruction framework. Study note: this is performance-critical and intentionally avoids function-call overhead or memory indirection beyond the lowcore access.
