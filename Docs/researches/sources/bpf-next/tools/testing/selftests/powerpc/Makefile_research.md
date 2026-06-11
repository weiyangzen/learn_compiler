# Research: sources/bpf-next/tools/testing/selftests/powerpc/Makefile

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/Makefile`
Purpose: top-level dispatcher for PowerPC selftests. It normalizes `ARCH` to `powerpc`, defines `SUB_DIRS` only for PowerPC builds, and forwards `all`, `run_tests`, `install`, `emit_tests`, and `clean` into each subdirectory with per-target `OUTPUT` paths. Integration depends on `../lib.mk` and `flags.mk`; the important study point is that this tree is largely architecture-gated and orchestrated as many independent sub-suites.
