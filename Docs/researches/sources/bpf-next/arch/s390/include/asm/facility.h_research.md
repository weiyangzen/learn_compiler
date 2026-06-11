# Research: sources/bpf-next/arch/s390/include/asm/facility.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/facility.h`
Purpose/role: facility-bit management and probing. It exposes the global `stfle_fac_list`, helpers to set/clear/test bits, a constant-facility fast path patched by alternatives, and `stfle()` wrappers for retrieving the hardware facility list.

Dependencies/integration: this is foundational for many other headers (`cpacf`, `cpufeature`, `cpu_mf`, `current`, `alternative`). Risks/study notes: `test_facility()` chooses among compile-time “always set” facilities, alternative-patched constant tests, and the runtime probed list, so it is both a correctness and hot-path performance primitive.
