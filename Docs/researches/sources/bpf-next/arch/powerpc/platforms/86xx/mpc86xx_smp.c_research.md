# Research: sources/bpf-next/arch/powerpc/platforms/86xx/mpc86xx_smp.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/mpc86xx_smp.c`
- Purpose/role: 86xx SMP secondary-core release and bring-up via reset-vector patching plus MCM port control.
- Key symbols/deps: `smp_86xx_release_core()`, `smp_86xx_kick_cpu()`, `__secondary_start_mpc86xx`, `patch_branch()`, `__secondary_hold_acknowledge`, `mpc86xx_smp_init()`.
- Risks/study notes: it temporarily rewrites the reset vector at `KERNELBASE + 0x100`, so correctness depends on tightly controlled early boot state and interrupt exclusion.
