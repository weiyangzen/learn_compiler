# Research: sources/binutils-gdb/sim/testsuite/h8300/cmpl.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/cmpl.s`
- Purpose/integration: tests `cmp.l` on the 32-bit H8 variants, with `h8sx`-only 3-bit immediate mode plus common 32-bit immediate and register comparisons; each block checks branch behavior (`beq/blt/bgt`) and register non-destruction.
- Important symbols/deps: gated by `sim_cpu == h8sx` for `cmp_l_imm3`; uses `set_grs_a5a5`, `test_h_gr32`, `test_gr_a5a5`, `pass/fail`.
- Risks/study notes: header comment says `'cmp.w'` although contents are `cmp.l`; CCR checks remain TODO, so arithmetic flag behavior is not fully covered.
