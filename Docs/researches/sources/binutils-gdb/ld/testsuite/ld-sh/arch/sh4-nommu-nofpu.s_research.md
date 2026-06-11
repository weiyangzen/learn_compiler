# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4-nommu-nofpu.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh4-nommu-nofpu.s`
- Purpose: generated corpus for the SH4 non-MMU, non-FPU subset; this is the clearest file for studying SH4 control/cache additions without FP noise.
- Important symbols/configuration: label `sh4_nommu_nofpu:`; comments are guarded by `arch_sh4_nommu_nofpu_up`.
- Visible instruction coverage: the introduced block adds `SGR` and `DBR` register moves (`ldc`, `ldc.l`, `stc`, `stc.l`), write-back cache/store-queue related ops `movca.l`, and cache maintenance instructions `ocbi`, `ocbp`, `ocbwb`. The rest is inherited SH3-nommu integer/control state.
- Dependencies/integration role: this file is the direct SH4 control-state delta used by later `sh4-nofpu` and full `sh4` supersets.
- Risks/study notes: the privileged/cache operations are syntax-only tests here; they do not validate runtime semantics. This file is the best place to isolate SH4-specific non-FPU encodings before adding MMU or FPU complexity.
