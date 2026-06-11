# Research: sources/bpf-next/arch/s390/include/asm/cmpxchg.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cmpxchg.h`
Purpose/role: implements `arch_cmpxchg`, `arch_try_cmpxchg`, `arch_xchg`, and 128-bit cmpxchg for s390. Important internals are `__cs_asm`, `__csg_asm`, byte/halfword emulation via word CAS loops, and the flag-output optimized try-cmpxchg paths.

Dependencies/integration: used by atomic code and generic lockless primitives. Risks/study notes: subword operations are endian/offset sensitive and update an aligned containing word, while 128-bit support assumes `cdsg` is present and exposed as always available.
