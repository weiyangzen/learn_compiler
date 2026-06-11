# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4-nommu-nofpu.s

Source group: `group-000266-33c6b0a9396e`
Grouped report: `Docs/researches/groups/group-000266-33c6b0a9396e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4-nommu-nofpu.s`
- Purpose: generated acceptance test for the SH4 no-MMU, no-FPU baseline that introduces SH4-specific cache and debug/system-register instructions.
- Important symbols/configuration: `.section .text`, label `sh4_nommu_nofpu:`, explicit new instructions include `ldc/stc` and `ldc.l/stc.l` for `SGR` and `DBR`, `movca.l`, and cache block operations `ocbi`, `ocbp`, `ocbwb`.
- Dependencies: generated from the opcode table; depends on architecture guard `arch_sh4_nommu_nofpu_up` embedded in comments.
- Integration role: this is the concrete source of many SH4 non-FPU instructions later inherited by `sh4-nofpu`, `sh4`, `sh4a-nofpu`, and `sh4a`.
- Risks and study notes: the visible architectural jump is mostly system/cache state, not core arithmetic. Because later files inherit this list wholesale, a bad opcode classification here propagates broadly across SH4-family tests.
