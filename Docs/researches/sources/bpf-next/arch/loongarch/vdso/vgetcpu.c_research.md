# Research: sources/bpf-next/arch/loongarch/vdso/vgetcpu.c

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/loongarch/vdso/vgetcpu.c`
- Purpose: fast userspace `getcpu()` implementation for LoongArch vDSO.
- Important symbols/config: `read_cpu_id()` uses inline asm `rdtime.d` on `CONFIG_64BIT`, else `rdtimel.w`; `__vdso_getcpu()` writes `*cpu` and looks up `vdso_u_arch_data.pdata[cpu_id].node` for `*node`.
- Dependencies: `asm/vdso.h` for `vdso_u_arch_data` and related arch vDSO state.
- Integration role: exposes `__vdso_getcpu`, which is also exported by the linker script as part of the public vDSO ABI.
- Risks/study notes: there is no bounds check before indexing `pdata[cpu_id]`; the function assumes the CPU ID source and kernel-populated per-CPU table are consistent. `unused` is intentionally ignored.
