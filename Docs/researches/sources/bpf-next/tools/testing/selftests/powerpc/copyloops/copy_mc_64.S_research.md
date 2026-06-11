# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copy_mc_64.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copy_mc_64.S`
Purpose: selftest copy-machine-check routine adapted from kernel copy code, with exception tables that return uncopied length on faults. Important symbols are `copy_mc_generic`, the `err1/err2/err3` exception-table macros, stack save/restore of nonvolatile registers, and the block-copy structure that aligns then copies 128B/64B/32B/16B tails. Integration is via `validate.c`-style harnesses and local `EXPORT_SYMBOL_GPL` stubs; study notes are fault-fixup correctness and precise remaining-byte accounting.
