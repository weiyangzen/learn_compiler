# Research: sources/bpf-next/arch/powerpc/kernel/vdso/getcpu.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/getcpu.S`
- Purpose: vDSO `__kernel_getcpu()` implementation.
- Important symbols/config: PPC64 reads packed CPU/node from `SPRN_SPRG_VDSO_READ`; non-SMP 32-bit returns zeros without touching SPRs. It conditionally stores into caller-provided `cpu`/`node` pointers and always reports success.
- Integration/risk/study notes: relies on `vdso_getcpu_init()` in `vdso.c` to seed the SPRG field. ABI is intentionally trivial; the config split explains why the linker scripts only export it in supported cases.
