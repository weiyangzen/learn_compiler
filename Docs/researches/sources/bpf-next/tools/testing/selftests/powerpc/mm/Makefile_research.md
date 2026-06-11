# Research: sources/bpf-next/tools/testing/selftests/powerpc/mm/Makefile

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mm/Makefile`
Registers the MM selftests, extended tests, generated temp file, special `-m64` flags for 64-bit-only cases, `-fno-stack-protector` for the load/store stack expansion test, and pthread linkage for a few targets. It integrates a wide spread of binaries into the common harness; important configuration risk is that per-target flags materially affect the exercised code paths.
