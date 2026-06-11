# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-ppr-dscr-vsx64l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-ppr-dscr-vsx64l.c`
Generated PPC64 Linux ISA 2.05 + AltiVec + VSX + PPR + DSCR description; it mirrors the 32-bit file but with 64-bit scalar widths, storing into `tdesc_powerpc_isa205_ppr_dscr_vsx64l`. Important symbols are `vs*h` high halves plus 64-bit `ppr` and `dscr`. Integration role is the 64-bit modern vector/control-state layout; risk is subtle width differences relative to 32-bit despite very similar feature names.
