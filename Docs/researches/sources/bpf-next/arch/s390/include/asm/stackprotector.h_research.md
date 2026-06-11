# Research: sources/bpf-next/arch/s390/include/asm/stackprotector.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/stackprotector.h`
Boot-time stack canary initialization for s390: copy `get_random_canary()` into both `current->stack_canary` and lowcore `stack_canary`. Dependency on `current.h`/`lowcore.h` shows the canary is mirrored into CPU-local lowcore state, not just task state.
