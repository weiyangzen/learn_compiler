# Research: sources/bpf-next/arch/powerpc/include/asm/spu_csa.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/spu_csa.h`
- Defines the SPU context save area and condensed save-state structures used during SPU suspend/restore.
- Key pieces are `spu_lscsa` for LS-side state, collapsed `spu_problem_collapsed` / `spu_priv1_collapsed` / `spu_priv2_collapsed`, and `spu_state` which aggregates all saved hardware-visible state plus mailbox and fault metadata.
- It integrates with SPU context-switch/save-restore code and depends on constants/types from `spu.h`; LS is explicitly aligned to 64K to avoid depending on SPU-target toolchains for structure layout.
- Risks/study notes: this file is extremely layout-sensitive and shared conceptually with SPU-side code; stop-status and decrementer flags are software conventions that restore code must interpret consistently.
