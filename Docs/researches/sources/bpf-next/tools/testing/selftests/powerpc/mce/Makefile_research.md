# Research: sources/bpf-next/tools/testing/selftests/powerpc/mce/Makefile

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mce/Makefile`
Minimal build glue for the machine-check test: builds `inject-ra-err`, includes shared `lib.mk`/`flags.mk`, and forces a dependency on `../harness.c`. Its integration role is just target registration; there is no per-target tuning beyond the standard selftests infrastructure.
