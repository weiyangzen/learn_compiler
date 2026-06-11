# Research: sources/bpf-next/arch/loongarch/vdso/vgetrandom.c

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/loongarch/vdso/vgetrandom.c`
- Purpose: thin LoongArch vDSO wrapper for `getrandom`.
- Important symbols/config: `__vdso_getrandom(void *buffer, size_t len, unsigned int flags, void *opaque_state, size_t opaque_len)` returns `__cvdso_getrandom(...)` unchanged.
- Dependencies: only `linux/types.h` is included here; actual work is delegated to external `__cvdso_getrandom`.
- Integration role: arch entrypoint exported by the linker script while reusing common vDSO getrandom logic.
- Risks/study notes: no local validation or translation occurs; behavior, state handling, and any error semantics live entirely in the delegated implementation.
