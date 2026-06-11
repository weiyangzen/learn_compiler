# Research: sources/bpf-next/arch/s390/include/asm/archrandom.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/archrandom.h`
Purpose/role: s390 hook for the kernel `arch_get_random_*` API. Only `arch_get_random_seed_longs()` is implemented, using `cpacf_trng()` when a static key says hardware TRNG is available and execution is in task context.

Dependencies/integration: depends on the CPACF PRNO/TRNG backend, static branching, and an `atomic64_t` byte counter. Study note: `arch_get_random_longs()` intentionally returns 0 here, so only seed randomness is sourced from hardware through this interface.
