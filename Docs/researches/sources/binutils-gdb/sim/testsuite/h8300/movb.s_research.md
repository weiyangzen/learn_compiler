# Research: sources/binutils-gdb/sim/testsuite/h8300/movb.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/movb.s`
- Purpose/integration: comprehensive `mov.b` suite for H8/H8S/H8SX covering immediate-to-reg/mem, reg-to-reg/mem, mem-to-reg, and on `h8sx` mem-to-mem plus exotic indexed and SBR-relative abs8 forms.
- Important symbols/deps: `.data` fixtures `byte_dst_dec`, `byte_src`, `byte_dst`; many commented raw encodings serve as assembler expectations; `sbr` is configured for abs8 cases via `ldc`.
- Risks/study notes: excellent source for byte addressing-mode legality and side effects, but there are visible syntax/consistency hazards (`mov.l #0xffffff04 er1`, mixed commas, a typo label `mov_b_reg8_to_indexw32:` lines) and some comparisons rely on seed register relationships rather than literal constants, so debugging requires tracking initial `a5a5` register state carefully.
