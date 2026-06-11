# Research: sources/bpf-next/arch/s390/include/asm/access-regs.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/access-regs.h`
Purpose/role: wraps save/restore of the 16 s390 access registers. `struct access_regs`, `save_access_regs()`, and `restore_access_regs()` are thin inline assembly helpers around `stamy`/`lamy`.

Dependencies/integration: includes instrumentation hooks so KASAN/KMSAN-style tooling sees the memory accesses. Study note: callers must provide a buffer sized for `NUM_ACRS`; the API intentionally operates on raw `unsigned int *` for ABI compatibility with signal/context code.
