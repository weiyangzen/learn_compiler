# Research: sources/bpf-next/arch/arm/boot/compressed/big-endian.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/big-endian.S`
- Purpose: flips the CPU into big-endian mode early in the decompressor for BE32 CPUs with CP15.
- Important symbols/config: direct CP15 `c1` control register manipulation setting bit 7.
- Dependencies/integration: included conditionally from the compressed build when `CONFIG_CPU_ENDIAN_BE32` and `CONFIG_CPU_CP15` are set.
- Risks/study notes: minimal but extremely sensitive; an endian-mode mismatch here would break the rest of early boot immediately.
